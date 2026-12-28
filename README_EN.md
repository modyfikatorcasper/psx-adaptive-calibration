# Modi PSX RAW — adaptive calibration research on DualShock and DualShock 2

[RAW tester](https://modyfikatorcasper.github.io/psx-adaptive-calibration/tester/) · [Polski](README.md) · [Full Polish research report](docs/ADAPTIVE_CALIBRATION_PL.md)

Research concluded on 11 October 2026. We investigated how stick movement history and replacement modules affect the center values reported by the tested PS1 and PS2 controllers.

## What we measured

On the tested DualShock 2 after replacement of the stick modules, the spread of right-stick return positions changed from **27/27 to 2/0 RAW units (X/Y)** between two directional trial series. After a prior rotation, the left-stick returns were **126–127/125**. In this series, **26,330 reports** were recorded without detected gaps or errors; values matched the controller frames.

## Conclusion

The observations support movement-history-dependent adaptation in the tested specimens. Repeatability is not the same as a perfect 128/128 center. These results do not reconstruct Sony's firmware, rule out initialization at connection, or establish uniform behavior across revisions. The tested PS1 was disassembled and the test conditions differed; the electrical characteristic of the nominal 60° replacement modules was not independently measured.

The RP2040-Zero Modi PSX Adapter preserves the reported 0–255 protocol values without added dead zones, scaling, smoothing or centering corrections in the RAW path. These are controller output bytes, not unprocessed ADC samples. Modi PSX Lab provides visualization and session export; saving a center sets a local reference, not a controller calibration. The public tester is read-only. Pressure readings were confirmed on the tested DS2; **rumble remains unverified and motor power is not connected**. The developer interface remains local.

## Materials

- [Research report](docs/ADAPTIVE_CALIBRATION_PL.md) · [Evidence and SHA-256 hashes](docs/research/center-2026-10-11/evidence.json)
- [Raw data, including interrupted trials](data/README.md)
- [Firmware 2.1 and licensing](firmware/README.md) · [Adapter documentation](docs/DIY_PL.md)

**Research and measurements: Kacper Lewandowski — Modi / modyfikator89 / Modyfikatorcasper**

Joypad OS, Pico SDK, and TinyUSB credits and license information: [NOTICE](NOTICE). This is an independent project.
