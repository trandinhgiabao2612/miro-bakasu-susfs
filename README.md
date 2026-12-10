# BakaSU + SUSFS for miro

Pre-built, patched `boot.img` files with **BakaSU** (kernel-based root) and **SUSFS** (root hiding) for the **Redmi K80 Pro / POCO F7 Ultra**.

Every image is built automatically by GitHub Actions from the official Android GKI kernel source, then packed into the stock `boot.img` of a specific HyperOS version. No manual building, no mystery binaries.

> ⚠️ **Use at your own risk.** Flashing a modified boot image can cause bootloops. Always keep your stock `boot.img` so you can restore it. I'm not responsible for bricked devices.

---

## 📱 Supported device

| | |
|---|---|
| Device | Redmi K80 Pro (China) / POCO F7 Ultra (Global) |
| Codename | `miro` |
| SoC | Snapdragon 8 Elite |
| Kernel | GKI `android15-6.6` (KMI generation 8) |
| ROM | Stock HyperOS only |

**Other devices are NOT supported**, even ones with the same kernel version. The image contains the stock ramdisk and header of miro.

---

## ✨ What's included

- **BakaSU**: a KernelSU-based root solution with a built-in SUSFS management tool in its manager app
- **SUSFS**: kernel-level hiding of root traces (paths, mounts, kernel info, etc.)
- **Matching kernel version string**: the kernel reports the same `uname` as stock
- Everything else is untouched: stock ramdisk, stock vendor modules, stock everything

---

## 📥 Download

Go to [Releases](../../releases) and download from a release named `bakasu-<HyperOS version>-<date>`:

- `bakasu-susfs-boot.img`: the patched boot image
- `BakaSU_*.apk`: the manager app

> ❗ **The HyperOS version MUST match exactly.** Check your version in *Settings → About phone*, then pick the release built from that same version. A boot image from a different version may bootloop or break things like Wi-Fi and camera.

---

## ✅ Requirements

- An **unlocked bootloader** (Xiaomi's official unlock process)
- A PC with [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) (`adb` / `fastboot`)
- The **stock `boot.img`** for your exact HyperOS version, as a backup (extract it from the fastboot ROM)
- Battery above 50%

---

## 🔧 How to flash

1. **Remove any other root first.** If you rooted with Magisk, KernelSU LKM mode, or a patched `init_boot`, flash your stock `init_boot.img` back:
   ```
   fastboot flash init_boot stock-init_boot.img
   ```

2. **Reboot to fastboot.** Power off, then hold *Power + Volume Down*. Or:
   ```
   adb reboot bootloader
   ```

3. **Check the connection.**
   ```
   fastboot devices
   ```

4. **Flash the patched boot image.**
   ```
   fastboot flash boot bakasu-susfs-boot.img
   ```

5. **Reboot.**
   ```
   fastboot reboot
   ```

6. **Install the BakaSU manager** APK like a normal app and open it. It should show *Working*.

7. **(Optional) Check SUSFS.** Open the SUSFS section in the BakaSU manager. It should show SUSFS as active with its version.

---

## 🆘 Bootloop? Restore stock

Go back to fastboot (*Power + Volume Down*) and flash your stock image:

```
fastboot flash boot stock-boot.img
fastboot reboot
```

Your data is not touched by flashing `boot`.

---

## 🔄 Updating HyperOS

1. Install the OTA update normally. This replaces the patched boot with stock, so you lose root.
2. Wait for a release matching the new HyperOS version, or build it yourself (see below).
3. Flash it again using the steps above.

---

## 🏗️ How it's built / Build it yourself

All builds run in [`.github/workflows/build.yml`](.github/workflows/build.yml).

**What the workflow does:**
1. Downloads the stock `boot.img` from a release tagged `stock-<version>`
2. Reads the stock kernel version and exact source commit from that image
3. Checks out the matching commit of the [Android common kernel](https://android.googlesource.com/kernel/common)
4. Integrates BakaSU and applies the SUSFS kernel patches
5. Builds the kernel with the same AOSP Clang version Google used
6. Replaces the kernel inside the stock `boot.img` using `magiskboot`
7. Publishes a new release with the patched image and the manager APK

**To build for a new HyperOS version (fork owners):**
1. Fork this repo and enable Actions
2. Extract `boot.img` from the fastboot ROM of that version
3. Create a new release with tag `stock-<HyperOS version>` (e.g. `stock-OS3.0.5.0`) and attach `boot.img`
4. Wait for the workflow to finish (around 40–60 min). A new `bakasu-...` release will appear.

You can also re-run a build from the **Actions** tab → *Build BakaSU + SUSFS (miro)* → *Run workflow*, entering an existing `stock-...` tag.

---

## 🙏 Credits

- [tiann/KernelSU](https://github.com/tiann/KernelSU): the original kernel-based root solution
- [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU): the KernelSU fork used here, with built-in SUSFS support
- [SukiSU-Ultra](https://github.com/SukiSU-Ultra/SukiSU-Ultra): the project BakaSU was forked from
- [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu): SUSFS
- [Android Open Source Project](https://android.googlesource.com/kernel/common): GKI kernel source and Clang toolchain
- [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk): `magiskboot`, used to unpack and repack the boot image

---

## 📄 License & source

The kernel is licensed under **GPL-2.0**. Each release lists the exact sources it was built from:
- Android common kernel commit
- BakaSU revision
- SUSFS branch

So the full source of every binary can be reproduced from this repo's workflow.

This repository's own files (workflow, scripts, docs) are under GPL-3.0.
