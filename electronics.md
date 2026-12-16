# Electronics

Status tags: ✅ verified on hardware · 🔧 designed, not yet built · ⬜ not started

## Why two boards

| Board | Role |
|---|---|
| **ESP32-S3** ("brain board") | Wi-Fi, microphone and speaker, screen eyes, ear LEDs, head touch. Will run the open-source xiaozhi voice firmware. |
| **Raspberry Pi Pico 2 W** ("spinal cord", MicroPython) | Motors and encoders, distance and cliff sensors, IMU, neck servo, battery monitoring, emergency stop, power-off. |

The boards talk over UART with a small fixed command set (forward, turn, nod, stop, query status), defined up front so each side can be developed and tested alone. Keeping motion and safety on the Pico means voice-firmware updates or crashes can't affect them, and the robot can still move, avoid edges and show expressions with the laptop off.

## Power chain 🔧

```
2S Li-ion pack ─ polyfuse ─┬─ soft-latch power switch ─┬─ TB6612 motor supply
                           │                           └─ 5 V buck ─ ESP32-S3, Pico, servo, LEDs
                           └─ USB-C charger (charges even when switched off)
```

- **Battery:** 7.4 V 2600 mAh (19.2 Wh), two 18650 cells with built-in protection. ✅ measured on arrival
- **Charging:** USB-C into a 2S charger board, to be reconfigured by swapping resistors for 2S and 0.9 A (below the pack's 1.2 A fast-charge limit). Estimated 3.5 h to full. The robot keeps running from the battery while plugged in.
- **Decoupling:** 470 µF bulk capacitors near the motor driver and near the ESP32/amplifier, so motor current spikes don't reset the ESP32.
- **Back-powering:** 1 kΩ in series on both UART lines, so one board can't power the other through its I/O pins.
- **Updates:** both USB ports end up hidden inside the shell, so firmware goes over Wi-Fi. The rear USB-C port also carries the ESP32's native USB data lines for wired flashing and logs.
- **Runtime:** estimated ~5–7 h talking and moving, ~10 h idle. To be measured after assembly.

## Planned safety interlocks 🔧

These are designed and wired into the schematics; the firmware will be written and tested during drive bring-up (January 2027).

| Hazard | Planned response |
|---|---|
| Picked up | All four cliff sensors see no desk → stop the tracks, confirm with the IMU |
| Table edge | Any cliff sensor sees a drop while driving or turning → stop and back away |
| Lost commands | No command for 0.3 s → Pico pulls the motor driver's standby pin low, both motors off |
| Stalled track | No encoder/IMU motion for 1–2 s → cut motor power |
| Gearbox damage | Above 6 V battery, PWM limits effective motor voltage to 6 V, where stall torque (~1.6 kg·cm per datasheet) stays under the gearbox limit |
| Deep discharge | At 6.4 V the Pico signals the power switch to turn the robot off (the pack's own protection only trips at 2.4 V/cell, too deep) |
| Overheating | Above 50 °C inside the shell: dim the screen and stop driving; higher, shut down |
| Firmware hang | Watchdogs on both boards |

Acceleration and braking will be ramped over 0.2–0.3 s so the tall, light robot doesn't tip.

## Sensors

**Cliff detection, 4× TCRT5000 IR reflective sensors.** ✅ height sweep and resistor choice tested · 🔧 rest designed
One at each corner, ahead of the front sprockets and behind the rear ones to leave braking distance. The four IR emitters share one NPN transistor switched by the Pico, which allows two things: emitters stay off when the robot is idle, and each reading can be taken once with the emitter on and once off, subtracting ambient light (desk lamp, sunlight). The threshold will be set automatically at startup, halfway between the desk and no-desk readings with hysteresis, so a new desk needs no calibration. Emitter resistors are 100 Ω instead of the module's 150 Ω, which made dark desk surfaces readable on the breadboard. The front pair goes to Pico ADC pins for the fastest response; the rear pair goes through an ADS1115 ADC.

**Front distance, VL53L0X time-of-flight.** ✅ bench-tested · 🔧 mounting
Mounted in the body, not the head, behind a small window. Looking perfectly level, it would see the desk surface about 14 cm ahead as an obstacle, so it sits on printed tilt shims (0°, 3° or 6°), chosen during assembly. There is no rear sensor: before reversing, the robot turns in place and looks with the front one.

**IMU, MPU6050.** ✅ bench-tested · 🔧 heading hold
For heading hold (straight lines, accurate turns) and confirming lift-off. Mounted upside down under the front deck, so the axes are remapped in firmware.

**Battery voltage.** 🔧 100 k / 47 k divider after the power switch into a Pico ADC pin.

## Expansion port 🔧

A rear dovetail rail; the same accessories are meant to fit a future larger robot. Contacts are reserved in the shell but not populated in v1:

| Pin | Signal |
|---|---|
| +5.08 mm | Switched battery voltage, through a 0.5 A polyfuse |
| +2.54 mm | GND |
| 0 | I2C SDA (220 Ω series, 10 kΩ pull-up inside) |
| −2.54 mm | I2C SCL (220 Ω series, 10 kΩ pull-up inside) |
| −5.08 mm | 3.3 V, through a 0.2 A polyfuse |

Accessories can draw about 150 mA. The interface block's connector is Qwiic-compatible.

## Carrier boards

Instead of hand-wired perfboard, two custom carrier boards (KiCad, to be fabbed at OSH Park) hold the modules on headers plus the discrete parts: cliff-sensor resistors, fuses, bulk capacitors, I2C protection. Board outlines and keep-out zones come straight from the mechanical model as a DXF, so the PCB and the enclosure share one source of truth.

- ✅ Schematics: all pin functions, harness ends and 27 passive values reviewed; 0 ERC errors, 0 warnings.
- ⬜ Layout: after the remaining modules' pinouts are measured. Before ordering, the layout will be printed 1:1 and the real modules placed on it.

A later version could move to a factory-assembled board with the chips soldered directly, removing most headers and modules.
