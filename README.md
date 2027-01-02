<h1 align="center">LineageOS for ASUS ZenFone 4 Max</h1>

<div align="center">

![LineageOS 18.1](https://img.shields.io/badge/LineageOS-18.1-167C80?logo=lineageos&logoColor=white)
![Device X00I / X00ID](https://img.shields.io/badge/Device-X00I%20%2F%20X00ID-425466)
![Kernel 4.19.325-cip138 ThinLTO](https://img.shields.io/badge/Kernel-4.19.325--cip138%20ThinLTO-425466)
![Android security patch 2026-12-05](https://img.shields.io/badge/Android%20patch-2026--12--05-167C80)
![SELinux Enforcing](https://img.shields.io/badge/SELinux-Enforcing-2E7D32)

</div>

Unofficial Android 11 build for the **ASUS ZenFone 4 Max and 4 Max Pro** (ZC554KL) using the Mi-Thorium vendor stack.

[**Releases**](https://github.com/swiftxzs/LineageOS-18.1_X00I/releases) Â· [Recovery](#recovery) Â· [Clean flash](#clean-flash) Â· [Update](#updating) Â· [Build from source](#building) Â· [Repositories](#source-trees)

## What works

| Hardware | Tested features |
| :--- | :--- |
| Network | Dual SIM, mobile data, Wi-Fi, Bluetooth and GPS |
| Cameras | 16 MP rear, wide-angle rear and front |
| Audio | Speaker, earpiece, microphone and headset buttons |
| Controls | Goodix & FocalTech fingerprint readers, Goodix & FT5436 touchscreens, Home, Back and Recents |
| LED | Dual Red/Green charging, notification & offline-charging battery-level LED |
| Sensors | All 41, including motion, compass, light and proximity |
| Security | SELinux Enforcing, `user` build (signed), PIN/Pattern lock, FBE v2 encryption on F2FS/ext4 |
| Storage & Memory | F2FS `/data` (with ext4 dirty-flash support), LZ4 SquashFS `/vendor`, 2 GB ZSTD ZRAM, FUSE passthrough |
| Battery | PMI8950 charging, 5,000 mAh power profile and real-zone thermal config |

<details>
<summary>Security patches, kernel and drivers</summary>

**Patch levels** Â· Android `2026-12-05` (backported â€” LineageOS 18.1 community backports on AOSP `2024-02-05` base) Â· Vendor `2020-03-05` (carried over from `asus/msm8937-common` `X00PD` Android 10; combines ASUS X00I Pie `16.0200.1907.28` board blobs and Mi-Thorium CAF `LA.UM.9.6.x` platform blobs)

| Component | Details |
|---|---|
| **Device** | ASUS ZenFone 4 Max / 4 Max Pro (`X00I` / `X00ID` / `ZC554KL`, dual-DTB `MSM8937` + `MSM8917`, `PMI8950`) |
| **OS** | LineageOS 18.1 (Android 11, **`user` build**, **SELinux Enforcing**, System-as-Root, F2FS/ext4 FBE v2, LZ4 `/vendor`, native VINTF `COMPATIBLE`) |
| **Kernel** | `4.19.325-cip138-st22-phoenix` â€” Clang 14 ThinLTO + LLD (`-mcpu=cortex-a53`), PSI LMKD, FUSE passthrough/BPF, `SECURITYFS`, `CONFIG_DEBUG_FS=n`, BBR, WireGuard 1.0, exFAT, ZSTD ZRAM, `HZ_250`, debloated |
| **CAF HALs** | Audio / Display / Media `LA.UM.9.6.4.r2-04300-89xx.QSSI13r2.0` Â· Adreno `LA.UM.9.6.3.r1-06200-89xx.0` |
| **Radio / GNSS** | `mithorium-common-4.19` (`IRadio@1.5`, `IImsRadio@1.6`, `IGnss@2.1`) |
| **Baseband** | `MPSS.JO.3.1-00138-8937_GENNS_PACK-3` |
| **Display & Touch** | `ili9881c`, `ili9885`, and `hx8394f` panels Â· Goodix `gt9xx` and FocalTech `ft5436` touchscreens |
| **Fingerprint** | Goodix `gx_fpd` and FocalTech `focal_fp` Â· `IBiometricsFingerprint@2.1` |
| **Sensors** | BMI160 accelerometer and gyroscope Â· AK09911 compass Â· LTR578 light and proximity |

</details>

## Flashing

> [!WARNING]
> Back up your files off the phone before unlocking or formatting. A clean install erases your data.
>
> Use **ASUS Android 9 Pie `16.0200.1907.28`** firmware.
### Recovery

Use the signed **Lineage Recovery (`recovery-v4.1.img`)** published on the [Releases](https://github.com/swiftxzs/LineageOS-18.1_X00I/releases/latest) page. It bundles the `4.19.325-cip138-st22` dual-DTB kernel, the **F2FS + FBE v2** `recovery.fstab` (so Format Data automatically creates `/data` as F2FS with inline encryption enabled), and the matching release signing key so ROM sideloads verify cleanly.

1. **Check your device.** Requires an ASUS ZenFone 4 Max / 4 Max Pro (ZC554KL, `X00I` / `X00ID`) with an unlocked bootloader on **ASUS Android 9 Pie `16.0200.1907.28`** firmware. Back up your data before unlocking or formatting.
2. **Set up your PC.** Install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) and make sure `adb` and `fastboot` are on your `PATH`.
3. **Download [`recovery-v4.1.img`](https://github.com/swiftxzs/LineageOS-18.1_X00I/releases/download/v2027.01.02-v4.1-lineage18.1/recovery-v4.1.img)** from the [latest release](https://github.com/swiftxzs/LineageOS-18.1_X00I/releases/latest).
4. **Enter Fastboot.** Power off the phone. Hold **Power + Volume Up** until Fastboot appears, then connect the phone to your PC over USB.
5. **Check the connection.** Open a terminal in the folder containing `recovery-v4.1.img` and run:

   ```bash
   fastboot devices
   ```

   Continue only if you see your phoneâ€™s serial number followed by `fastboot`.

6. **Flash the recovery partition.** Wait for both transfer and write to report `OKAY`:

   ```bash
   fastboot flash recovery recovery-v4.1.img
   ```

7. **Boot straight into recovery.** Hold **Volume Down** while running the command below so Android doesnâ€™t overwrite recovery on first boot:

   ```bash
   fastboot reboot
   ```

   Confirm that you see **Lineage Recovery** and **Apply update** before continuing.

### Clean flash

Use this for a first install, to switch `/data` to **F2FS**, or when switching from stock or an unencrypted/FDE build to FBE v2. Already running `v3` (`ext4`) and want to keep your data? See [Updating](#updating) (`v4` supports both F2FS and ext4 `/data`).

1. **Back up your data** to a computer or external drive. Check that your phone is the ZC554KL and runs ASUS firmware `16.0200.1907.28`.
2. **Check your setup.** Youâ€™ll need ADB on your PC and the signed [Lineage Recovery (`recovery-v4.1.img`)](#recovery) installed on the phone.
3. **Download the ROM.** Save the latest X00I ZIP from [Releases](https://github.com/swiftxzs/LineageOS-18.1_X00I/releases/latest) to your PC. Leave it zipped. If you want Google apps, download an **ARM64 Android 11** GApps ZIP too.
4. **Open recovery.** If youâ€™re already there, continue to step 5. Otherwise, power off the phone and hold **Power + Volume Down**.
5. **Format data.** Select **Factory reset** > **Format data/factory reset** > **Format data** (formats `/data` as **F2FS** with FBE v2).
6. **Start ADB sideload.** Connect the phone to your PC over USB, then select **Apply update** > **Apply from ADB**.
7. **Flash the ROM.** Open a terminal in the download folder and run:

   ```bash
   adb sideload lineage-18.1-20270102-UNOFFICIAL-X00I.zip
   ```

   With `recovery-v4.1.img`, the release-key signature verifies automatically. Wait for recovery to confirm the installation succeeded.

8. **Optional â€” flash GApps.** Before the first boot, repeat steps 6 and 7 using the GApps ZIP instead of the ROM ZIP.
9. **Reboot.** Select **Reboot system now**.

### Updating

For a dirty flash from an earlier build of this ROM, **do not format data** unless the release notes require a clean install.

1. Read the [release notes](https://github.com/swiftxzs/LineageOS-18.1_X00I/releases), back up your data and download the new X00I ZIP.
2. Power off the phone and hold **Power + Volume Down** to enter recovery.
3. Connect over USB and follow [steps 6 and 7](#clean-flash) with the new ROM ZIP.
4. Once recovery confirms the update succeeded, reboot into Android.

## Building

On Linux, install `repo`, Git LFS and `curl` before syncing the [X00I manifest](local_manifests/x00i-18.1.xml).

```bash
mkdir -p ~/lineage-18.1 && cd ~/lineage-18.1
repo init -u https://github.com/LineageOS/android.git -b lineage-18.1 --git-lfs
mkdir -p .repo/local_manifests
curl -fL https://raw.githubusercontent.com/swiftxzs/LineageOS-18.1_X00I/main/local_manifests/x00i-18.1.xml \
  -o .repo/local_manifests/x00i-18.1.xml
repo sync -c --force-sync --no-clone-bundle --no-tags -j$(nproc)

# Apply included build patches (Settings security patch date & audio HAL C99 fix)
git -C packages/apps/Settings apply /path/to/LineageOS_X00I/patches/0001-settings-backported-security-patch-date.patch
git -C hardware/mithorium/audio/LA.UM.9.6.4.r2-04300-89xx.QSSI13r2.0/hal apply /path/to/LineageOS_X00I/patches/0002-mithorium-audio-c99-spkr-protection.patch

source build/envsetup.sh
breakfast X00I
mka bacon -j$(nproc)
```

## Source trees

- **Android** â€” [Device tree](https://github.com/swiftxzs/android_device_asus_X00I) Â· [Vendor blobs](https://github.com/swiftxzs/proprietary_vendor_asus_X00I)
- **Kernel** â€” [Linux kernel](https://github.com/swiftxzs/kernel_msm-4.19) Â· [Board configuration](https://github.com/swiftxzs/kernel_devicetree_xiaomi-msm8937)
- **Drivers** â€” [Touch and fingerprint](https://github.com/swiftxzs/kernel_techpack_xiaomi-msm8937) Â· [Audio](https://github.com/swiftxzs/kernel_techpack_audio-legacy) Â· [Camera](https://github.com/swiftxzs/kernel_techpack_camera-legacy)
- **Documentation** â€” [Porting guide](https://github.com/swiftxzs/zenfone4max-4.19-port)

<details>
<summary>Branches and X00I changes</summary>

[**android_device_asus_X00I**](https://github.com/swiftxzs/android_device_asus_X00I) Â· `mithorium-4.19`

X00I device tree rebased onto `mithorium-common`: System-as-Root & `cache`-as-`/vendor` partition layout, FBE v2 (`inlinecrypt`), `X00IFrameworksResOverlay` (5000 mAh power profile), `qcom-tpd.kl` & headset keylayouts, `vendor.prop`, and Goodix `gx_fpd` Enforcing SELinux/VINTF bring-up.

[**proprietary_vendor_asus_X00I**](https://github.com/swiftxzs/proprietary_vendor_asus_X00I) Â· `mithorium-4.19`

Conflict-free X00I proprietary blobs extracted from ASUS Pie (zero overlap with `mithorium-common`): 3-camera `QCamera` + ArcSoft stack, 41-sensor SSC HAL (`sensors.qti`), Goodix `gx_fpd`, GateKeeper/Keystore, and Adreno `a530` firmware.

[**kernel_msm-4.19**](https://github.com/swiftxzs/kernel_msm-4.19) Â· `mithorium/a13/master`

Linux `4.19.325-cip138-st22` kernel with `x00i_defconfig`: Clang 14 ThinLTO, TCP BBR, `fq`/`fq_codel`, WireGuard 1.0, exFAT, ZSTD + ZRAM writeback, `HZ_250`, power-efficient workqueues, and stripped unused drivers/debug overhead.

[**kernel_devicetree_xiaomi-msm8937**](https://github.com/swiftxzs/kernel_devicetree_xiaomi-msm8937) Â· `dts/mi8937/4.19/master`

Custom `x00i/` board DTS: PMI8950 battery/charging, clean `audio.dtsi` (dropped unused `wsa881x`/`tasha`), Goodix GT917D 400 kHz I2C + all 8 TLMM pinctrl states + 3-key capacitive map (`Back`/`Recents`), and `pstore`/`ramoops`.

[**kernel_techpack_xiaomi-msm8937**](https://github.com/swiftxzs/kernel_techpack_xiaomi-msm8937) Â· `techpack/mi8937/4.19/master`

Out-of-tree MSM8937 board drivers: Goodix `gt9xx-mi8937` touchscreen with X00I `BTN_TOUCH` reporting and Goodix fingerprint (`goodix_fp-santoni`).

[**kernel_techpack_audio-legacy**](https://github.com/swiftxzs/kernel_techpack_audio-legacy) Â· `audio/4.19/mithorium/master`

Legacy MSM8937 WCD/ASoC audio kernel driver stack for `msm8952-snd-card-mtp`.

[**kernel_techpack_camera-legacy**](https://github.com/swiftxzs/kernel_techpack_camera-legacy) Â· `camera/LA.UM.8.6.r1-05300-89xx.0/4.19/mithorium`

Legacy MSM8937 V4L2/ISP camera kernel driver stack supporting X00I's 3 sensors (`ov16880` rear/front + `ov5675` wide-angle).

[**zenfone4max-4.19-port**](https://github.com/swiftxzs/zenfone4max-4.19-port) Â· `main`

Companion repo: `default.xml` kernel manifest, `x00i-mithorium.xml` ROM manifest, symlink/repack scripts, and porting docs.

</details>

## Reporting problems

[Open an issue](https://github.com/swiftxzs/LineageOS-18.1_X00I/issues/new/choose) with your ROM build, phone model, previous ASUS firmware and recovery. Attach a logcat if you can, with phone numbers, IMEI and account details removed.

## License

The guide and manifest in this repository use the [MIT License](LICENSE). The ROM, kernel, source trees and vendor blobs keep their own licenses.

## Credits

- [**LineageOS**](https://github.com/LineageOS) â€” LineageOS 18.1 & ongoing community security backports
- [**Mi-Thorium**](https://github.com/Mi-Thorium) ([@me-cafebabe](https://github.com/me-cafebabe) & contributors) â€” `mithorium-common`, Linux 4.19 MSM8937 kernel/techpacks, and CAF `LA.UM.9.6.x` HALs & GPU blobs
- [**SebaUbuntu**](https://github.com/SebaUbuntu) â€” Original X00I device tree and vendor bring-up
- [**CIP Project**](https://www.cip-project.org/) â€” Linux 4.19-cip LTS security backports
- **ASUS & Qualcomm CAF** â€” Stock X00I firmware and MSM8937 platform support
