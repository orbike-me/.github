# Roadmap

There are no dates here, because each stage depends on the result of the one before. The same plan is on [orbike.me/get-involved](https://orbike.me/get-involved/).

## Done

- Seven versions of the 3D model, each with a [report](https://github.com/orbike-me/docs) of its calculations and tests.
- Firmware logic, schematics and a CAN protocol for the lights and the access guard, [tested on a computer](https://github.com/orbike-me/orbike-electronics).
- A [1:10 model for 3D printing](https://github.com/orbike-me/orbike-3d-print) of version 7.1, with a working pedal drive, and an earlier one of [version 6](https://github.com/orbike-me/orbike-3d-print/tree/v6). Every file slices, but nobody has printed them yet.

## The path to a vehicle

| Stage | What we do | Done when |
| --- | --- | --- |
| **1. Electronics on a table** (next) | One board, 128 LEDs, a steering sensor and a gyroscope | We know how fast the board draws one picture and how much power it takes, and a phone video shows no flicker |
| 2. Boards talking to each other | Two boards on one cable, and the guard with its relay. Still no motor | The picture follows the steering, and permission to ride changes only when parked |
| 3. A phone as the key | The app with real Bluetooth and NFC instead of a simulator | A phone unlocks the guard without the internet |
| 4. Into the vehicle | Circuit boards, housings and cables, then fitting them into a full-size prototype | Someone has ridden it |

The setup for stage 1 is described in [bench-test.md](https://github.com/orbike-me/orbike-electronics/blob/main/docs/bench-test.md). Nothing has been bought yet.

## Work that can start today

These do not wait for the electronics:

- **Print the 1:10 model** and tell us which parts do not fit.
- **Check the strength** of the frame, the lean joints, the cam and the [pedal drive](https://github.com/orbike-me/docs/blob/main/reports/R18-version-7.md). Nobody has calculated it.
- **Test the riding position** with a simple full-size mock-up. The knees bend more than on a bicycle, and only a person can say if that is comfortable.
- **Weigh real parts.** The shape of the cam depends on where the centre of mass is, and today's masses are estimates.

Open tasks: [mechanics](https://github.com/orbike-me/docs/issues), [3D printing](https://github.com/orbike-me/orbike-3d-print/issues), [electronics and code](https://github.com/orbike-me/orbike-electronics/issues).
