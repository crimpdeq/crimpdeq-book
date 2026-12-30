# Crimpdeq

<p style="text-align:center;"><img src="assets/logo.png" width="40%"></p>

Meet Crimpdeq, a portable digital force sensor for climbers, coaches, and therapists who want to measure and train finger strength, pulling power, and endurance. It is inspired by the [Tindeq Progressor](https://tindeq.com/product/progressor/) and is compatible with both the [Tindeq](https://tindeq.com/) and [Frez](https://www.frez.app/) apps.

## Specs

These specs describe the current PCB V4 with its matching case and firmware.

- Rechargeable battery with USB-C charging, also while switched off
- Battery level reporting with a MAX17048 fuel gauge
- RGB status LED for connection and low-battery status
- ADS1220 24-bit load-cell ADC
- Communicates via Bluetooth Low Energy (BLE)
- Open-source firmware written in Rust
- Source-available PCB design, viewable online at [tscircuit.crimpdeq.com](https://tscircuit.crimpdeq.com/)
- Source-available 3D-printable case design
- Automatic sleep when inactive
- Compatible with the Tindeq Progressor app ([Android](https://play.google.com/store/apps/details?id=com.progressor) | [iOS](https://apps.apple.com/app/tindeq-progressor/id1380412428))
- Compatible with the Frez app (formerly ClimbHarder) ([Android](https://play.google.com/store/apps/details?id=com.holdtight.climbharder) | [iOS](https://apps.apple.com/app/climbharder-no-hang-training/id6730120024))
- Sampling rate: 175 Hz by default, selectable from 20 to 1000 Hz with the Crimpdeq app and kept across reboots (80 Hz on PCB V1 and V2)
- Linear, quadratic, or piecewise linear calibration, fitted on the device and selected with the Crimpdeq app
- Full-scale design load: 1500 N (~150 kg)
- Precision:
  - 0.05 kg between 0 and 99 kg
  - 0.1 kg between 100 and 150 kg
- Operating temperature: 0 to 40 C
- Dimensions: 87 x 50.5 x 26.3 mm (case `v4.1.0`)
- Uses the [Tindeq Progressor API](https://tindeq.com/progressor_api/)

> ⚠️ **Warning**: Some values depend on the load cell used in this project. If you use a different load cell, those values may change.

## Book Contents

This book is a practical guide to understanding Crimpdeq and building your own. It covers assembly, calibration, firmware internals, and the PCB and 3D-printable case design.

> ⚠️ **Note**: If you want to reproduce this project, feel free to reach out by email (sergio.gasquez@gmail.com), [X (formerly Twitter)](https://x.com/Sergio_Gasquez), or [Bluesky](https://bsky.app/profile/sergiogasquez.bsky.social).

## Building and sharing

The [PCB](https://github.com/crimpdeq/crimpdeq-pcb/blob/main/LICENSE) and
[case](https://github.com/crimpdeq/crimpdeq-case/blob/main/LICENSE) have separate
hardware licenses. Check the terms for each revision you use. Section 3 of
the Crimpdeq Non-Commercial Hardware License 1.0 allows paid fabrication
for non-commercial personal, educational or research builds. Under that
license, sales require prior written permission.

The app and firmware code are available under MIT or Apache-2.0.
The book’s original text, photos and illustrations use [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Credit Crimpdeq, identify changes and share adaptations under the same terms.
See the [license](https://github.com/crimpdeq/crimpdeq-book/blob/main/LICENSE)
for code examples, schematics and third-party material.
