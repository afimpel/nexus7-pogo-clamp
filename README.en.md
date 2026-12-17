# nexus7

[Español](README.md) · **English**

<p align="center">
  <img src="docs/portada_en.png" alt="nexus7: 2012 Nexus 7, clamp for the side contacts">
</p>

A project to reuse a **2012 Nexus 7 Wi-Fi** (`grouper`) as a Home Assistant panel: power it through the side contacts and build 3D-printed mounts.

## The official Android version

Google publishes the factory image:

1. Go to [developers.google.com/android/images](https://developers.google.com/android/images) and accept the terms (**Acknowledge**).
2. Find **"nakasi" for Nexus 7 (Wi-Fi)**. `nakasig` is the 3G model.
3. Download **5.1.1 (LMY47V)**: `nakasi-lmy47v-factory-5a0bb059.zip`.
4. Compare its SHA-256 with the one listed in that row.

## Side contacts

<p align="center">
  <img src="docs/pinout_en.png" alt="Pinout of the four side contacts" width="80%">
</p>

The pinout comes from community reports, not from ASUS. **Check it with a multimeter before applying power.** 5 V only: anything higher will destroy the tablet.

If the tablet's back cover or screen is lifting, the battery is swollen: do not charge it or leave it plugged in.

| Power only | Power and audio |
|---|---|
| ![Power wiring](docs/conexion-alimentacion_en.png) | ![Power and audio wiring](docs/conexion-audio_en.png) |

With a PC power supply: **red = +5 V**, **black = GND**. Yellow is 12 V, **do not use it**.

## 3D printing

### C-clamp

[`STL/pinza-c.stl`](STL/pinza-c.stl): spans the tablet from edge to edge, with catches, and holds 4 Dupont wires against the contacts. It has `+` and `−` marks.

- `+` goes towards the micro-USB end.
- The edge of the clamp sits about 23 mm from that end.
- Print it lying on its C profile, no supports, in PETG.
- The distance between contacts 1 and 4 (10.5 mm) is measured. The tablet width (120 mm) and the distance from the micro-USB end are estimated: measure first.
- Dupont pins have no spring. Check continuity and that there are no bridges before connecting 5 V.

## Prompt

Want to build something similar with an AI assistant? See [`prompt.en.md`](prompt.en.md), or [`prompt_lite.en.md`](prompt_lite.en.md), the short version to unstick Android, suitable for almost any Android tablet. It has only been tried with the Nexus 7: the flashing steps assume `fastboot`, and on devices that use another tool (Samsung or several MediaTek ones, for example) the assistant will have to adapt them.

## Versions

| Release | Branch | What it brings |
|---|---|---|
| [`n7-202612-v1.0.1`](https://github.com/afimpel/nexus7-pogo-clamp/releases/tag/n7-202612-v1.0.1) | [`version1.0`](https://github.com/afimpel/nexus7-pogo-clamp/tree/version1.0) | The lite prompt is now only for unsticking Android, with its scope stated in the README. |
| [`n7-202612-v1.0.0`](https://github.com/afimpel/nexus7-pogo-clamp/releases/tag/n7-202612-v1.0.0) | [`version1.0`](https://github.com/afimpel/nexus7-pogo-clamp/tree/version1.0) | C-clamp for the side contacts, pinout, wiring diagrams and how to get the official Android. |

All versions, in [`docs/versions.en.md`](docs/versions.en.md).

- **Releases:** the full list is in [Releases](https://github.com/afimpel/nexus7-pogo-clamp/releases) and the details of each one in [`CHANGELOG.en.md`](CHANGELOG.en.md). The version is in [`VERSION`](VERSION).
- **Branches:** each major version has its `versionN.0` branch, pointing to its latest release; `main` is the latest, even if unreleased.
- **Making a release:** [`docs/make_release.en.md`](docs/make_release.en.md).

## License

[GNU GPL version 3](LICENSE) (copyleft): you can use, change and share it, always with the source and under the same license.
