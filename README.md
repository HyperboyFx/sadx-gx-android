# sadx-gc-android
Unofficial Android launcher for the GameCube version of Sonic Adventure DX, built on the Dolphin emulator. No game files included: pick your own disc image and press Start. Preconfigured for low-end phones.
# SADX GC for Android

An unofficial Android launcher for the GameCube version of **Sonic Adventure DX**, built on top of the [Dolphin emulator](https://github.com/dolphin-emu/dolphin).

The app has a single screen: select your own game file, press **START**, and play. Emulator settings are preconfigured for low-end phones, so there are no menus to fiddle with.

> **No game data is included.** You must provide a disc image dumped from a copy of the game that you own.

---

## Requirements

**Device**

- Android 7.0 (API 24) or newer
- 64-bit ARM processor (`arm64-v8a`), which covers nearly all phones from the last several years
- A GPU with Vulkan 1.1 support (default backend), or OpenGL ES 3.0 if you switch the backend (see *Configuration*)
- At least 3 GB of RAM recommended
- About 2 GB of free storage (disc image plus shader cache)

**Game file**

- A disc image of *Sonic Adventure DX* for GameCube that you dumped yourself
- Supported formats: `.iso`, `.gcm`, `.rvz`, `.ciso`, `
