# xtensa-esp-elf-android

Native Android (`aarch64`) GCC toolchain for ESP32, ESP32-S2, and ESP32-S3 (Xtensa). Built against Android Bionic (API 24+) — no root or Linux chroot/proot required.

## Download

Get `xtensa-esp-elf-<version>-aarch64-linux-android.tar.xz` from the [Releases](https://github.com/mcu4droid/xtensa-esp-elf-android/releases) page.

## Install

Extract it to an executable location (for example, your app's private directory or Termux `$HOME`, not `/sdcard`):

```bash
tar -xf xtensa-esp-elf-*-aarch64-linux-android.tar.xz -C "$HOME"
export PATH="$HOME/xtensa-esp-elf/bin:$PATH"
xtensa-esp-elf-gcc --version
```

Built for Android 7.0 (API 24) or newer, 64-bit ARM (`aarch64`) only.

## Build

Open the **Actions** tab, select **Build**, optionally set `ct_ng_ref` for a specific `espressif/crosstool-NG` tag, and press **Run workflow**. The shared build steps are in [mcu4droid/build-scripts](https://github.com/mcu4droid/build-scripts).

## Credits

Built with [Espressif's crosstool-NG](https://github.com/espressif/crosstool-NG). GCC, binutils and the C libraries keep their own licenses.
