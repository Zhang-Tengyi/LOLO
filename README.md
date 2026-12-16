# LO — a palm-sized desktop companion robot

A small tracked robot (98 × 116 × 116 mm) that lives on my desk. It is being built to chat in English and Chinese, show its mood through screen eyes, and roam the desk without falling off. I'm designing and building it end to end: mechanical design, electronics and firmware.

**Status (Dec 2026):** first full-enclosure test print; sensors bench-tested; voice pipeline running on my laptop. Assembly planned for January 2027.

<!-- TODO: hero image here, e.g. ![LO](media/lo_cad_iso.png); replace with a photo after assembly -->

## What I've done so far

- Designed the whole enclosure in SolidWorks, driven by one global-variable table (~300 parameters), so a measured part that differs from its datasheet is a one-number change.
- Chose fits from printed test coupons and measured parts: snap-fit interference 0.15 mm, motor foam slot 0.6 mm, battery hatch widened to 76 mm.
- Brought up the IMU, time-of-flight and cliff sensors on a Pico 2 W in MicroPython, and measured cliff-sensor response vs height to pick a fixed mounting height.
- Split the electronics into a real-time "spinal cord" (Pico) and a voice "brain" (ESP32-S3), and drew two carrier-board schematics in KiCad (0 ERC errors).
- Got the voice server and a local LLM running on my laptop, about 3–4 s per reply.

## Progress

✅ done / verified · 🔄 in progress · 🔧 designed, not built yet · ⬜ not started

| Area | Item | Status |
|---|---|---|
| Mechanical | Parametric enclosure V2.1 | ✅ designed |
| | Tolerance coupons: snap fit, motor foam preload, heat-set inserts | ✅ tested |
| | Full-enclosure test fit | 🔄 printing |
| Electronics | IMU, ToF, cliff sensors on breadboard | ✅ bench-tested |
| | Carrier board schematics | ✅ ERC clean |
| | Carrier board layout and fab | ⬜ |
| Motion | Motors + encoders, wheel-speed PID, IMU heading hold | ⬜ motors in hand |
| Safety | Cliff stop, lift stop, command watchdog, stall cutoff, low-voltage shutdown | 🔧 designed |
| Voice & AI | Voice server + local LLM on laptop | ✅ running |
| | Voice and screen eyes on the ESP32-S3 | ⬜ |
| Integration | Final assembly, runtime test | ⬜ |

## How it's organized

```mermaid
flowchart LR
  subgraph Laptop
    SRV["Voice server<br/>(xiaozhi-esp32-server)"] --> LLM["Local LLM<br/>(Ollama)"]
    SRV -.-> CLOUD["Cloud LLM<br/>(fallback)"]
  end
  subgraph Robot
    BRAIN["ESP32-S3 brain board<br/>mic · speaker · screen eyes<br/>ear LEDs · head touch"]
    SPINE["Pico 2 W spinal cord<br/>MicroPython"]
    BRAIN <-->|UART commands| SPINE
    SPINE --> DRV["TB6612 driver<br/>2× gearmotor + encoder"]
    SPINE --> SENS["VL53L0X ToF · 4× TCRT5000 cliff<br/>MPU6050 IMU · battery monitor"]
    SPINE --> NECK["MG90S neck servo"]
  end
  BRAIN <-->|Wi-Fi| SRV
```

Motion and safety stay on the Pico so a crash or update on the voice side can't drive the robot off the table, and so the robot still moves and shows expressions with the laptop off. The motion code takes wheel size, track width and motor specs as parameters, so it can be reused on a planned larger version (Raspberry Pi 5, ROS 2, lidar).

## Key specs

| | |
|---|---|
| Drive | Tracks, 2× Pololu 210:1 micro metal gearmotors with encoders |
| Controllers | Raspberry Pi Pico 2 W (RP2350), ESP32-S3 |
| Sensors | VL53L0X ToF, 4× TCRT5000 cliff, MPU6050 IMU |
| Power | 2S Li-ion 7.4 V 2600 mAh, USB-C charging |
| Runtime | ~5–7 h active (estimate, to be measured) |
| Build | FDM PLA, 0.15 mm layers |

## More detail

- [Mechanical design](docs/mechanical.md): layout, design decisions, alternatives I rejected
- [Electronics](docs/electronics.md): power, planned safety interlocks, sensors, expansion port
- [Test log](docs/test-log.md): dated bench tests and the numbers behind each choice

Firmware will be added here as each subsystem is verified on hardware.

Built with SolidWorks, KiCad, PrusaSlicer / Cura, MicroPython, [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) firmware, [xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) and Ollama. Open-source projects are linked, not copied into this repo.
