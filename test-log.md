# Test log

Bench tests behind the design numbers, newest first. Estimates are labeled as such until measured on the assembled robot.

## 2026-12-14 · Heat-set inserts

Pressed real inserts into the printed test-hole coupon before printing the lower shell. The 4.2 mm hole passed, so the lower shell design was printed unchanged.
<!-- TODO: check wording of "4.2 mm"; add photo of a pressed insert -->

## 2026-12-08 · Motor cradle and battery fit

- **Foam preload:** printed motor straps with three foam slot depths (0.4 / 0.5 / 0.6 mm). 0.6 mm held the motor firmly while the output shaft could still be pushed in and out by hand. The test also showed the strap didn't stop sideways motion, which led to the redesigned strap (see [mechanical design](mechanical.md#motor-retention-after-testing)).
- **Battery:** datasheet 72 × 38 × 19.5 mm; measured 73–74 × 37 × 19 mm (protection board and heat shrink at the lead end). Battery hatch widened from 74 to 76 mm.

## 2026-12-01 · IMU and ToF sensor bring-up

Breadboard with the Pico 2 W, MicroPython test script.

| Sensor | Check | Result |
|---|---|---|
| MPU6050 | WHO_AM_I | 0x68 ✓ |
| | Lying flat, Z axis | 1.03 g ✓ |
| | AD0 tied to 3V3 | address moves to 0x69 ✓ |
| VL53L0X | Model ID registers | 0xEE 0xAA 0x10 ✓ |
| | XSHUT to GND | disappears from the I2C bus ✓ |
| | Ranging | 58–321 mm across test distances ✓ |

The VL53L0X driver is a MicroPython port based on Pololu's library, now verified on real hardware. No solder bridges found in the continuity check.

## 2026-12-01 → 12-02 · Snap-fit interference

Printed ear-cup snap-fit coupons at 0.1 and 0.2 mm interference. Both snapped on and held; chose 0.15 mm for the final part.

## 2026-11-26 · Voice pipeline on laptop

Voice server and local LLM running on the laptop end to end, about 3–4 s from end of speech to start of reply.

## 2026-11-24 · Cliff sensor height sweep

TCRT5000 module over a black desk, 16-bit ADC reading (0–65535, higher = less reflection).

| Height above desk | Reading |
|---|---|
| 1 mm | in blind zone, reads like no desk |
| 2 mm | 35,432 |
| 3–6 mm | 21,700–29,200 |
| 10–12 mm | ~39,000–41,000 |
| No desk (lifted) | 65,350–65,500 |

All four sensors behaved alike. Takeaways: keep the sensor at least 2.5 mm above the desk; anywhere from 2 to 12 mm is clearly distinguishable from a drop, so a fixed 8 mm bracket with an auto-threshold is enough (no adjustable mount). Dark mats and glass desks still need their own check.
