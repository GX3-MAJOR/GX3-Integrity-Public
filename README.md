# GX3 Integrity

**GX3 MAJOR | GX3 TEAM**

![Android 10–17](https://img.shields.io/badge/Android-10%E2%80%9317%20(64--bit)-3DDC84?logo=android&logoColor=white)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Telegram: GreatGamingGurus](https://img.shields.io/badge/Telegram-GreatGamingGurus-26A5E4?logo=telegram&logoColor=white)](https://t.me/GreatGamingGurus)

An APK-free Play Integrity module for **Android 10–17 (64-bit)**, supporting **Magisk**, **KernelSU**, and **APatch** with **Zygisk** enabled.

## Overview

GX3 Integrity provides a self-contained, APK-free Android root module maintained by **GX3 MAJOR | GX3 TEAM**. No separate companion app or activation key is required.

## Features

- **Play Integrity Checks:** Supports Basic, Device, and Strong integrity checks on compatible 64-bit Android 10–17 devices.
- **Automatic Conflict Handling:** Automatically checks for conflicting integrity modules during installation to keep setups clean.
- **Signed Release Data:** Official release packages and included setup metadata are signed for authenticity.
- **No Separate Companion App or Key Required:** Everything needed to run is bundled inside the module package.
- **Broad Root Manager Compatibility:** Designed for **Magisk**, **KernelSU**, and **APatch** with an enabled **Zygisk** implementation.

## Installation

1. **Flash ZIP:** Download the latest module ZIP from [Releases](https://github.com/GX3-MAJOR/GX3-Integrity-Public/releases) and flash it in your root manager (**Magisk**, **KernelSU**, or **APatch**).
2. **Keep Zygisk Enabled & Reboot:** Ensure **Zygisk** is enabled and reboot your device.
3. **Connect & Run Action:** Connect to the internet and tap **Action** on **GX3 Integrity** in your root manager's Modules tab if needed to complete or refresh setup.

> [!NOTE]
> Remove any other Play Integrity modules and reboot before installing GX3 Integrity. Use an independent Play Integrity checker app to verify verdicts.

## Support & Custom Development

For bug reports, inquiries, or custom Android and root module development:

- **Telegram:** [@GreatGamingGurus](https://t.me/GreatGamingGurus)
- **Bug Reports:** Open an issue in [Issues](https://github.com/GX3-MAJOR/GX3-Integrity-Public/issues) using the bug report template (include your device model, Android version, root manager, Zygisk implementation, and exact logs/errors; never share personal data or key files).
- **Additional Docs:** [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)

## Credits

Component notices and licenses are preserved in the repository and module archives:

- [Tricky Store OSS](https://github.com/beakthoven/TrickyStoreOSS)
- [PlayIntegrityFix](https://github.com/KOWX712/PlayIntegrityFix)
- [local_cxa_atexit_finalize_impl](https://github.com/5ec1cff/local_cxa_atexit_finalize_impl)
