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

Want to build something similar with an AI assistant? See [`prompt.en.md`](prompt.en.md).

## Versions

The version is in [`VERSION`](VERSION) and the changes in [`CHANGELOG.en.md`](CHANGELOG.en.md).
