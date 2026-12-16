# Electronics

## Why two boards

| Board | Role |
|---|---|
| **ESP32-S3** ("brain board") | Wi-Fi, microphone and speaker, screen eyes, ear LEDs, head touch. Runs the open-source xiaozhi voice firmware. |
| **Raspberry Pi Pico 2 W** ("spinal cord", MicroPython) | Motors and encoders, distance and cliff sensors, IMU, neck servo, battery monitoring, emergency stop, power-off. |

The boards talk over UART with a small fixed command set (forward, turn, nod, stop, query status), defined first so each side can be developed and tested alone. Keeping motion and safety on the Pico means voice-firmware updates or crashes can't affect them, and the robot still moves, avoids edges and shows expressions with the laptop off.

## Power chain

```
2S Li-ion pack ─ polyfuse ─┬─ soft-latch power switch ─┬─ TB6612 motor supply
                           │                           └─ 5 V buck ─ ESP32-S3, Pico, servo, LEDs
                           └─ USB-C charger (charges even when switched off)
```

- **Battery:** 7.4 V 2600 mAh (19.2 Wh), two 18650 cells with built-in protection.
- **Charging:** USB-C into a 2S charger board, reconfigured by swapping resistors to 2S and 0.9 A (below the pack's 1.2 A fast-charge limit). About 3.5 h to full. The robot keeps running from the battery while plugged in.
- **Decoupling:** 470 µF bulk capacitors near the motor driver and the ESP32/amplifier so motor current spikes don't reset the ESP32.
- **Back-powering:** 1 kΩ in series on both UART lines, so one board can't power the other through its I/O pins.
- **Updates:** both USB ports are hidden inside the shell, so firmware goes over Wi-Fi. The rear USB-C port also carries the ESP32's native USB data lines for wired flashing and logs.

## Safety interlocks

| Hazard | Response |
|---|---|
| Picked up | All four cliff sensors see no desk → tracks stop immediately, confirmed by the IMU |
| Table edge | Any cliff sensor sees a drop while driving or turning → stop and back away |
| Lost commands | Pico gets no command for 0.3 s → pulls the motor driver's standby pin low, both motors off |
| Stalled track | No encoder/IMU motion for 1–2 s → motor power cut |
| Gearbox damage | When the battery is above 6 V, PWM limits effective motor voltage to 6 V; at that voltage stall torque (~1.6 kg·cm, 0.36 A) stays under the gearbox limit |
| Deep discharge | At 6.4 V the Pico signals the power switch to turn the whole robot off (the pack's own protection only trips at 2.4 V/cell, too deep) |
| Overheating | Above 50 °C inside the shell: dim the screen and stop driving; higher, shut down |
| Firmware hang | Watchdogs on both boards |

Acceleration and braking are ramped over 0.2–0.3 s so the tall, light robot doesn't tip.

## Sensors

**Cliff detection (4× TCRT5000 IR reflective sensors).** One at each corner, ahead of the front sprockets and behind the rear ones to leave braking distance. The four IR emitters share one NPN transistor switched by the Pico, which gives two benefits: emitters are off when the robot is idle, and each reading is taken once with the emitter on and once off, so ambient light (desk lamp, sunlight) is subtracted out. The threshold is set automatically at startup as the midpoint between the desk and no-desk readings, with hysteresis, so moving to a new desk needs no calibration knob. Emitter resistors are 100 Ω instead of the module's 150 Ω, which made dark desk surfaces readable (verified on breadboard). The front pair goes to Pico ADC pins for fastest response; the rear pair goes through an ADS1115 ADC.

**Front distance (VL53L0X time-of-flight).** Mounted in the body, not the head, behind a small window. Looking perfectly level, it reads the desk surface about 14 cm ahead as an obstacle, so it sits on printed tilt shims (0°, 3° or 6°), chosen during assembly. There is no rear sensor: before reversing, the robot turns in place and looks with the front one.

**IMU (MPU6050).** Heading hold for straight lines and accurate turns, plus confirming lift-off. Mounted upside down under the front deck, so the axes are remapped in firmware.

**Battery voltage.** 100 k / 47 k divider after the power switch into a Pico ADC pin.

## Expansion port

A rear dovetail rail that the same accessories will fit on the future larger robot. Electrical (contacts reserved, not populated in v1):

| Pin | Signal |
|---|---|
| +5.08 mm | Switched battery voltage, through a 0.5 A polyfuse |
| +2.54 mm | GND |
| 0 | I2C SDA (220 Ω series, 10 kΩ pull-up inside) |
| −2.54 mm | I2C SCL (220 Ω series, 10 kΩ pull-up inside) |
| −5.08 mm | 3.3 V, through a 0.2 A polyfuse |

Accessories may draw about 150 mA. The interface block's connector is Qwiic-compatible.

## Carrier boards

Instead of hand-wired perfboard, two custom carrier boards (KiCad, fab at OSH Park) hold the modules on headers plus the discrete parts (cliff-sensor resistors, fuses, bulk capacitors, I2C protection). Board outlines and keep-out zones come straight from the mechanical model as a DXF, so the PCB and the enclosure share one source of truth.

- Phase 1, schematics: done. All pin functions, harness ends and 27 passive values reviewed; 0 ERC errors, 0 warnings.
- Phase 2, layout: after the remaining modules' pinouts are measured. Before ordering, the layout will be printed 1:1 and real modules placed on it.

A later version could move to a factory-assembled board with the chips soldered directly, removing most headers and modules.
