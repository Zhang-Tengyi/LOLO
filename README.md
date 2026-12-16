# LO — a palm-sized desktop companion robot

LO is a small tracked robot that lives on my desk. It chats in English and Chinese, shows its mood through animated screen eyes, wanders around the desk without falling off, and can be switched into a "pet mode" where it only answers with expressions, beeps and movement.

I'm designing and building it end to end (mechanical design, electronics, firmware and the software stack) as a personal project while job hunting in Boston.

> **Status (Dec 2026):** enclosure V2.1 is in its first test-fit print; sensors and drive motors bench-tested; the voice/LLM pipeline runs on my laptop. Full assembly is planned for January 2027.

<!-- TODO: hero photo or CAD render here, e.g. ![LO](media/lo_cad_iso.png) -->

## Highlights

- **Parametric mechanical design.** The whole robot is modeled in SolidWorks and driven by one global-variable table (~300 parameters), so a change to a component size propagates to every part. Body 98 × 84 × 52 mm; about 98 × 116 × 116 mm with the head.
- **Tolerances set by testing, not guessing.** Snap-fit interference, heat-set insert holes, motor foam preload and battery clearances were each chosen from printed test coupons and measured parts. See the [test log](docs/test-log.md).
- **Two-board architecture.** A Raspberry Pi Pico 2 W ("spinal cord") handles real-time motion and safety; an ESP32-S3 ("brain board") handles voice, display and Wi-Fi; a laptop runs the language model. A crash on the voice side can never drive the robot off the table.
- **Safety designed in from the start.** Four cliff sensors with ambient-light cancellation, lift detection, a 0.3 s command watchdog, stall cutoff, low-voltage shutdown, and motors voltage-limited so a stall can't strip their own gearboxes.
- **Custom carrier boards.** Two KiCad boards replace perfboard wiring; schematics are complete and pass ERC with 0 errors, layout is next.
- **Hybrid AI.** A local LLM when the laptop is on, a cloud model when it's off, and an offline pet mode with wake word and simple commands when there's no network.

## System architecture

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

**Behavior in three layers:**

| Layer | Runs on | Examples |
|---|---|---|
| Instinct | Robot (Pico / ESP32) | blink, wiggle when the head is touched, stop instantly when picked up |
| Mood & state | Robot | happy, sleepy, bored, "missed you" when I sit back down at the desk |
| Thinking | Laptop LLM | conversation, English practice, reminders, web lookups, calling motion tools ("go forward a bit, then spin") |

The motion layer is written to be board-agnostic (wheel size, track width and motor specs are parameters), so it carries over to a planned larger version on a Raspberry Pi 5 with ROS 2 and lidar.

## Specs

| | |
|---|---|
| Size | Body 98 × 84 × 52 mm; overall ≈ 98 × 116 × 116 mm |
| Drive | Tracks, 2× Pololu 210:1 micro metal gearmotors with magnetic encoders (≈ 2527 counts per output rev) |
| Controllers | Raspberry Pi Pico 2 W (RP2350, MicroPython); ESP32-S3 |
| Sensors | VL53L0X time-of-flight (front), 4× TCRT5000 IR cliff sensors, MPU6050 IMU, battery voltage divider |
| Interaction | 170 × 320 ST7789 LCD eyes, 2× WS2812 ear rings, I2S mic + amplifier, capacitive head touch, servo nod |
| Power | 2S Li-ion 7.4 V 2600 mAh (19.2 Wh), USB-C charging at 0.9 A, 5 V buck regulator, soft-latch power switch |
| Runtime (estimated) | ~5–7 h talking and moving, ~10 h idle; to be measured after assembly |
| Expansion | Rear dovetail rail with reserved 5-pin pogo contacts (Qwiic-compatible I2C, fused 5 V/3.3 V) |
| Fabrication | FDM PLA, 0.15 mm layers |

## Progress

- [x] Requirements and system architecture (Nov 2026)
- [x] Parametric enclosure V2.1 in SolidWorks
- [x] Tolerance coupons: snap fit, motor cradle foam preload, heat-set inserts
- [x] Sensor bring-up on breadboard: IMU, ToF, cliff sensors
- [x] Laptop voice + local LLM pipeline (~3–4 s response time)
- [x] Carrier board schematics in KiCad (ERC clean)
- [ ] First full-enclosure test print and test fit *(in progress)*
- [ ] Drive bring-up: motor control, encoder odometry, wheel-speed PID
- [ ] Heading hold (IMU) and cliff / lift safety on the real chassis
- [ ] Voice and screen eyes running on the ESP32-S3
- [ ] Carrier board layout and fabrication
- [ ] Final assembly and runtime test

## Documentation

- [Mechanical design](docs/mechanical.md): layout, key design decisions and the alternatives I rejected
- [Electronics](docs/electronics.md): power chain, safety interlocks, sensor design, expansion port
- [Test log](docs/test-log.md): dated bench tests and the numbers behind each design choice

Firmware and test scripts will be added here as each subsystem is verified on hardware.

## Built with

SolidWorks · KiCad · PrusaSlicer / Cura · MicroPython (Thonny) · ESP-IDF-based [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) firmware · [xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) · Ollama

Open-source projects are linked, not copied into this repo.
