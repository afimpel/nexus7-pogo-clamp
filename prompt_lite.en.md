# Prompt lite: unbrick a stuck Android

[Español](prompt_lite.md) · **English**

The short version, only to bring the tablet back to life (the rest of the project is in [`prompt.en.md`](prompt.en.md)). Copy everything below the line and paste it into an AI assistant that can run commands on your PC, for example [Claude Code](https://claude.com/claude-code). First connect it over USB and fill in the `<...>` parts.

---

I have a <brand and model> running Android that <what it does: stuck on the logo, reboots, shuts down>. It is connected over USB. I want it to boot again. Work in English.

1. Identify it without changing anything (`lsusb`, `adb devices`, `fastboot devices`). If other phones are connected, leave them alone.
2. Ask me whether there is data to save. Ask for confirmation before erasing or unlocking the bootloader.
3. Ask me to check the battery (swollen, hot) and to charge it. Use a good cable, straight into the PC.
4. Try what erases nothing first (forced reboot, wipe cache from recovery).
5. If that is not enough, use the manufacturer's official image. I accept the download terms myself. Verify the checksum and flash partition by partition. If `fastboot -w` fails to format, build the empty images and flash them.
6. If USB drops or a write fails, stop and tell me what state it is in.
7. Do not call it fixed until it boots (`sys.boot_completed=1`) and stays stable for 5 minutes.
