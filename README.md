# BakaSU + SUSFS for miro

Pre-built kernel images with **BakaSU** (kernel-based root) and **SUSFS** (root hiding) for the **Redmi K80 Pro / POCO F7 Ultra**.

Every build is made automatically by GitHub Actions from the Android GKI kernel source and published in three formats: a ready-to-flash `boot.img`, a recovery-flashable zip of that same image, and a kernel-only **AnyKernel3** zip.

> ⚠️ **Use at your own risk.** Flashing a modified kernel can cause bootloops. Always keep a backup of your current `boot.img` so you can restore it. I'm not responsible for bricked devices.

---

## 📱 Supported device

| | |
|---|---|
| Device | Redmi K80 Pro (China) / POCO F7 Ultra (Global) |
| Codename | `miro` |
| SoC | Snapdragon 8 Elite |
| Kernel | GKI `android15-6.6` (KMI `android15-8`) |

Both phones are the same hardware with the same codename. They only differ in ROM region.

**Other devices are NOT supported**, even ones with the same kernel version.

---

## 🧪 Status

| Setup | Status |
|---|---|
| Stock HyperOS + `boot.img` (fastboot) | 🧪 Not tested yet |
| Stock HyperOS + `boot-recovery.zip` | 🧪 Not tested yet |
| Stock HyperOS + AnyKernel3 zip | 🧪 Not tested yet |
| AOSP / custom ROMs | 🧪 Not tested yet |

If you test any of these, please open an issue with your device, ROM and result.

---

## ✨ What's included

- **BakaSU**: a KernelSU-based root solution with built-in SUSFS support
- **SUSFS**: kernel-level hiding of root traces (paths, mounts, kernel info, etc.)
- **Stock-like version string**: the kernel reports the same `uname` as the stock kernel it was built for
- Nothing else is changed: no ramdisk changes, no vendor module changes

---

## 📥 Download

Go to [Releases](../../releases). Each `bakasu-<HyperOS version>-<date>` release contains:

| File | Flash with | Version restriction |
|---|---|---|
| `bakasu-susfs-boot.img` | **fastboot** | **Exact HyperOS version** |
| `bakasu-susfs-boot-recovery.zip` | **recovery** (the same `boot.img`, packed as a zip) | **Exact HyperOS version** |
| `bakasu-susfs-AnyKernel3.zip` | **recovery** or a **kernel flasher app** (kernel only) | None, any miro ROM with the same KMI |

**Manager app:** not included. Get the BakaSU manager from the [official BakaSU project](https://github.com/Baka-SU/BakaSU), choosing a version that matches the BakaSU revision listed in the release notes.

> ❗ **Which file should I use?**
> - Not rooted yet, have a PC → `boot.img` via fastboot
> - Not rooted yet, have a recovery, no PC → `boot-recovery.zip`
> - Already rooted, or using another ROM version → AnyKernel3 zip
> - Flashing a custom ROM in recovery → AnyKernel3 zip right after the ROM

---

## ✅ Requirements

- An **unlocked bootloader** (Xiaomi's official unlock process)
- A PC with [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools), for the fastboot method
- A **backup of your current `boot.img`** (from your ROM's fastboot package or recovery)
- Battery above 50%

---

## 🔧 Method 1: `boot.img` via fastboot

Use this for your first root on stock HyperOS.

1. **Check your HyperOS version** in *Settings → About phone*. Download the release built from **exactly** that version.

2. **Remove any other root first.** If you rooted with Magisk, KernelSU LKM mode, or a patched `init_boot`, flash your stock `init_boot.img` back:
   ```
   fastboot flash init_boot stock-init_boot.img
   ```

3. **Reboot to fastboot.** Power off, then hold *Power + Volume Down*. Or:
   ```
   adb reboot bootloader
   ```

4. **Flash and reboot.**
   ```
   fastboot flash boot bakasu-susfs-boot.img
   fastboot reboot
   ```

5. **Install the BakaSU manager** and open it. It should show *Working*. The SUSFS section should show SUSFS as active.

---

## 🔧 Method 2: `boot-recovery.zip` (recovery)

The same image as Method 1, packed so a recovery can flash it. It replaces your `boot` partition entirely, so it **must match your exact HyperOS version**.

1. Reboot to recovery
2. Flash the zip, or sideload it:
   ```
   adb sideload bakasu-susfs-boot-recovery.zip
   ```
   If the recovery says *"Signature verification failed"*, choose *Yes / Install anyway*.
3. Reboot to system

---

## 🔧 Method 3: AnyKernel3 zip

The zip contains only the kernel. It patches the `boot.img` that is **already on your phone**, so it isn't tied to one ROM version.

### With a kernel flasher app (already rooted)
1. Open a kernel flasher app (e.g. Kernel Flasher, Horizon Kernel Flasher), or the flash option in your root manager
2. Select `bakasu-susfs-AnyKernel3.zip` and flash
3. Reboot

### With a custom recovery
1. Reboot to recovery
2. Flash the zip, or sideload it:
   ```
   adb sideload bakasu-susfs-AnyKernel3.zip
   ```
   If the recovery says *"Signature verification failed"*, choose *Yes / Install anyway*.
3. Reboot

### Together with a custom ROM ⚠️ A/B devices
miro is an A/B device. A ROM flashed in recovery goes to the **inactive** slot. Follow this order, or the kernel ends up on the wrong slot:

1. Flash the ROM
2. **Reboot to recovery** (this switches to the new slot)
3. Flash the AnyKernel3 zip (or `boot-recovery.zip` if the ROM matches the exact version)
4. Reboot to system

> AOSP / custom ROMs are **not tested yet**. They should work if the ROM uses a GKI kernel with KMI `android15-8`, which is the case for ROMs built on stock miro vendor.

---

## 🆘 Bootloop? Restore

Go to fastboot (*Power + Volume Down*) and flash your backup:

```
fastboot flash boot your-backup-boot.img
fastboot reboot
```

Flashing `boot` does not touch your data.

---

## 🔄 After an OTA update

An OTA replaces the kernel with stock, so you lose root. Then either:
- Flash the `boot.img` or `boot-recovery.zip` built for the new HyperOS version (wait for a new release, or build it yourself), or
- Use a custom recovery and flash the AnyKernel3 zip

---

## 🏗️ How it's built

All builds run in [`.github/workflows/build.yml`](.github/workflows/build.yml).

1. Downloads the stock `boot.img` from a release tagged `stock-<version>`
2. Reads the stock kernel version and source commit from that image
3. Fetches the [Android common kernel](https://android.googlesource.com/kernel/common) at that exact commit. If Google hasn't published it yet, it falls back to the latest `android15-6.6` branch (same KMI). Each release notes which one was used.
4. Integrates BakaSU and applies the SUSFS kernel patches
5. Builds the kernel with the AOSP Clang version required by the source (with ccache)
6. Packs the kernel into the stock `boot.img` (with `magiskboot`)
7. Packages the AnyKernel3 zip (kernel only) and the `boot-recovery.zip` (full image)
8. Publishes a release with all three files

### Build it yourself (fork owners)
1. Fork this repo and enable Actions
2. Extract `boot.img` from the fastboot ROM of the HyperOS version you want
3. Create a release with tag `stock-<HyperOS version>` (e.g. `stock-OS4.0.3.0.XOMCNXM`), attach `boot.img`, tick **Set as a pre-release**, and publish
4. Wait for the workflow to finish. A new `bakasu-...` release will appear.

To rebuild an existing version (for example after a BakaSU or SUSFS update), go to **Actions → Build BakaSU + SUSFS (miro) → Run workflow** and enter the `stock-...` tag.

---

## 🙏 Credits

- [tiann/KernelSU](https://github.com/tiann/KernelSU): the original kernel-based root solution
- [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU): the KernelSU fork used here, with built-in SUSFS support
- [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu): SUSFS
- [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3): the flashable zip template (used for both zips)
- [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk): `magiskboot`, used to unpack and repack the boot image
- [Android Open Source Project](https://android.googlesource.com/kernel/common): GKI kernel source and Clang toolchain

---

## 📄 License & source

The kernel is licensed under **GPL-2.0**. Each release lists the exact sources it was built from (kernel commit, BakaSU revision, SUSFS revision), so every binary can be rebuilt with this repo's workflow.

This repository's own files (workflow, scripts, docs) are under GPL-3.0.
