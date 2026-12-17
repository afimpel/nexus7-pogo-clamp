# Prompt: recover an old tablet and build it a panel mount

[Español](prompt.md) · **English**

Copy everything below the line and paste it into an AI assistant that can run commands on your PC, for example [Claude Code](https://claude.com/claude-code). Fill in the `< >` parts.

---

I have an old tablet, a <brand and model>, that <what is wrong with it>. I want to use it as a <Home Assistant or other> panel. Work in English.

## Part 1: recover it

- First identify the device without changing anything (`adb`, `fastboot`, `lsusb`). If other phones are connected, leave them alone.
- Ask me whether there is data to save. Do not erase or unlock the bootloader without my confirmation.
- Before flashing, ask me to check the battery (swollen, hot) and to charge it.
- Use the manufacturer's official image. I accept the download terms myself. Verify the checksum.
- If USB drops or a write fails, stop and tell me what state it is in.

## Part 2: power and mount it

- Find the pinout of the contacts, tell me the source and whether it is official, and have me check it with a multimeter.
- Only <voltage> on the contacts, with a fuse.
- Draw a wiring diagram.

## Part 3: 3D models

- Parametric OpenSCAD: <wall mount / desk mount / clamp>, with <connectors>.
- Mark any measurement you do not have as estimated. Ask me for the missing ones saying where to measure from, or for a photo with a ruler.
- If you do not understand a shape, show me a text sketch and confirm before modelling.
- Every change is a new version (`-v2`, `-v3`): never overwrite files.
- Show me a render and check it before delivering. Offer a small test piece.
- Do not say something works if it has not been printed or tested.
