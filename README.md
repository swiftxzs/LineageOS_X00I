<h1 align="center">LineageOS for ASUS ZenFone 4 Max</h1>

<div align="center">

![LineageOS 18.1](https://img.shields.io/badge/LineageOS-18.1-167C80?logo=lineageos&logoColor=white)
![Device X00I / X00ID](https://img.shields.io/badge/Device-X00I%20%2F%20X00ID-425466)
![Kernel 4.19.325-cip138 ThinLTO](https://img.shields.io/badge/Kernel-4.19.325--cip138%20ThinLTO-425466)
![Android security patch 2026-12-05 (backported)](https://img.shields.io/badge/Android%20patch-2026--12--05%20(backported)-167C80)
![SELinux Enforcing](https://img.shields.io/badge/SELinux-Enforcing-2E7D32)

</div>

Unofficial Android 11 build for the **ASUS ZenFone 4 Max and 4 Max Pro** (ZC554KL) using the Mi-Thorium vendor stack.

[**Releases**](https://github.com/swiftxzs/LineageOS_X00I/releases) · [Recovery](#recovery) · [Clean flash](#clean-flash) · [Update](#updating) · [Build from source](#building) · [Repositories](#source-trees)

## What works

| Hardware | Tested features |
| :--- | :--- |
| Network | Dual SIM, mobile data, Wi-Fi, Bluetooth and GPS |
| Cameras | 16 MP rear, wide-angle rear and front |
| Audio | Speaker, earpiece, microphone and headset buttons |
| Controls | Goodix fingerprint reader, Home, Back and Recents |
| LED | Dual Red/Green charging & notification LED (solid green when full) |
| Sensors | All 41, including motion, compass, light and proximity |
| Security | SELinux Enforcing, `user` build (signed), PIN/Pattern lock, FBE v2 encryption |
| Battery | PMI8950 charging, 5,000 mAh power profile and real-zone thermal config |

<details>
<summary>Security patches, kernel and drivers</summary>

**Patch levels** · Android `2026-12-05` (backported — LineageOS 18.1 community backports on AOSP `2024-02-05` base) · Vendor `2020-03-05` (carried over from `asus/msm8937-common` `X00PD` Android 10; combines ASUS X00I Pie `16.0200.1907.28` board blobs and Mi-Thorium CAF `LA.UM.9.6.x` platform blobs)

| Component | Details |
|---|---|
| **Device** | ASUS ZenFone 4 Max / 4 Max Pro (`X00I` / `X00ID` / `ZC554KL`, MSM8937 + PMI8950) |
| **OS** | LineageOS 18.1 (Android 11, **`user` build**, **SELinux Enforcing**, System-as-Root, native VINTF `COMPATIBLE`) |
| **Kernel** | `4.19.325-cip138-st22-phoenix` — Clang 14 ThinLTO + LLD (`-mcpu=cortex-a53`), PSI LMKD enabled, `CONFIG_DEBUG_FS=n`, BBR, WireGuard 1.0, exFAT, ZRAM, `HZ_250` |
| **CAF HALs** | Audio / Display / Media `LA.UM.9.6.4.r2-04300-89xx.QSSI13r2.0` · Adreno `LA.UM.9.6.3.r1-06200-89xx.0` |
| **Radio / GNSS** | `mithorium-common-4.19` (`IRadio@1.5`, `IImsRadio@1.6`, `IGnss@2.1`) |
| **Baseband** | `MPSS.JO.3.1-00138-8937_GENNS_PACK-3` |
| **Fingerprint** | Goodix `gx_fpd` · `IBiometricsFingerprint@2.1` |
| **Sensors** | BMI160 accelerometer and gyroscope · AK09911 compass · LTR578 light and proximity |

</details>

## Flashing

> [!WARNING]
> Back up your files off the phone before unlocking or formatting. A clean install erases your data.
>
> Use **ASUS Android 9 Pie `16.0200.1907.28`** firmware.
### Recovery

Install **one** recovery. If you already have either one, skip to [Clean flash](#clean-flash) or [Updating](#updating).

<details>
<summary><strong>Lineage Recovery by SebaUbuntu</strong> (recommended)</summary>


1. **Check your device.** These steps require a ZenFone 4 Max or Max Pro (ZC554KL, `X00I` / `X00ID`) with an unlocked bootloader. Back up your data before unlocking.
2. **Set up your PC.** Install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) and make sure `adb` and `fastboot` are on your PATH.
3. **Download [SebaUbuntu’s recovery.img](https://lineage.sebaubuntu.dev/X00I/20210902/recovery.img).** From the [2 September 2021 X00I folder](https://lineage.sebaubuntu.dev/X00I/20210902/), you only need `recovery.img`. Leave `boot.img` and the older ROM ZIP alone.
4. **Enter Fastboot.** Power off the phone. Hold **Power + Volume Up** until Fastboot appears, then connect the phone to your PC over USB.
5. **Check the connection.** Open a terminal in the folder containing `recovery.img` and run:

   ```bash
   fastboot devices
   ```

   Continue only if you see your phone’s serial number followed by `fastboot`. If the list is empty, check the cable and USB drivers.

6. **Flash the recovery partition.** Wait for both the transfer and write to report `OKAY`. Stop if either fails.

   ```bash
   fastboot flash recovery recovery.img
   ```

7. **Boot straight into recovery.** Hold **Volume Down** while running the command below. Keep holding it until recovery opens so Android doesn’t restore stock recovery on first boot.

   ```bash
   fastboot reboot
   ```

   Confirm that you see **Lineage Recovery** and **Apply update** before proceeding. If stock recovery opens, stop before formatting data.

</details>

<details>
<summary><strong>Official TWRP by Team Win</strong> (3.2.2-0, July 2018)</summary>

[Team Win’s X00I guide](https://twrp.me/asus/asuszenfone4max.html) · [All official X00I downloads](https://dl.twrp.me/X00I/)

This image predates Android 11. Compatibility with this ROM is unverified. If you plan to boot stock ASUS firmware again, **keep System read-only**. Team Win warns that modifying System can prevent the stock kernel from booting because of dm-verity.

1. **Check the prerequisites.** Confirm your phone is the ZC554KL (`X00I` / `X00ID`) with an unlocked bootloader. Install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) and add the folder to your PATH.
2. **Download [twrp-3.2.2-0-X00I.img](https://dl.twrp.me/X00I/twrp-3.2.2-0-X00I.img.html)** from Team Win. Compare the file’s SHA-256 with the checksum on the download page. Stop if they differ.
3. **Enter Fastboot.** Power off the phone, hold **Power + Volume Up** until Fastboot appears, then connect it to your PC over USB.
4. **Check the connection.** Open a terminal in the download folder and run:

   ```bash
   fastboot devices
   ```

   Continue only if the phone’s serial number appears with `fastboot`.

5. **Flash TWRP** to the recovery partition. Wait for both the transfer and write to report `OKAY`. Stop if either fails.

   ```bash
   fastboot flash recovery twrp-3.2.2-0-X00I.img
   ```

6. **Boot directly into TWRP.** Hold **Volume Down** while running the command below. Keep holding it until the recovery screen appears.

   ```bash
   fastboot reboot
   ```

   Confirm you see the **Team Win** screen before proceeding. If stock recovery appears, stop before wiping anything.

</details>

### Clean flash

Use this for a first install or when switching ROMs. Already running this build? See [Updating](#updating).

1. **Back up your data** to a computer or external drive. Check that your phone is the ZC554KL and runs ASUS firmware `16.0200.1907.28`.
2. **Check your setup.** You’ll need ADB on your PC and [Lineage Recovery or TWRP](#recovery) on the phone.
3. **Download the ROM.** Save the X00I ZIP from [Releases](https://github.com/swiftxzs/LineageOS_X00I/releases) to your PC. Leave it zipped. If you want Google apps, download an **ARM64 Android 11** GApps ZIP too.
4. **Open recovery.** If you’re already there, continue to step 5. Otherwise, power off the phone and hold **Power + Volume Down**.
5. **Format data.** Follow the instructions for your recovery only.
   - **Lineage Recovery** → Factory reset → Format data/factory reset → Format data.
   - **TWRP** → Wipe → Format Data → type `yes`. Then go to Wipe → Advanced Wipe, select Dalvik / ART Cache and System, and swipe to wipe.
6. **Start ADB sideload.** Connect the phone to your PC over USB.
   - **Lineage Recovery** → Apply update → Apply from ADB.
   - **TWRP** → Advanced → ADB Sideload → swipe to start.
7. **Flash the ROM.** Open a terminal in the download folder and run the following command, replacing the example filename with your ZIP’s name.

   ```bash
   adb sideload lineage-18.1-20261218-UNOFFICIAL-X00I.zip
   ```

   If Lineage Recovery warns about the unofficial `testkey` signature, select **Yes** only if you’ve verified the ZIP and trust its source. Wait for recovery to confirm the installation succeeded.

8. **Optional — flash GApps.** Before the first boot, repeat steps 6 and 7 using the GApps ZIP instead of the ROM ZIP.
9. **Reboot.** Select **Reboot system now** in Lineage Recovery or **Reboot → System** in TWRP.

### Updating

For a dirty flash from an earlier build of this ROM, **do not format data** unless the release notes require a clean install.

1. Read the [release notes](https://github.com/swiftxzs/LineageOS_X00I/releases), back up your data and download the new X00I ZIP.
2. Power off the phone and hold **Power + Volume Down** to enter recovery.
3. Connect over USB and follow [steps 6 and 7](#clean-flash) with the new ROM ZIP.
4. Once recovery confirms the update succeeded, reboot into Android.

## Building

On Linux, install `repo`, Git LFS and `curl` before syncing the [X00I manifest](local_manifests/x00i-18.1.xml).

```bash
mkdir -p ~/lineage-18.1 && cd ~/lineage-18.1
repo init -u https://github.com/LineageOS/android.git -b lineage-18.1 --git-lfs
mkdir -p .repo/local_manifests
curl -fL https://raw.githubusercontent.com/swiftxzs/LineageOS_X00I/main/local_manifests/x00i-18.1.xml \
  -o .repo/local_manifests/x00i-18.1.xml
repo sync -c --force-sync --no-clone-bundle --no-tags -j$(nproc)

source build/envsetup.sh
breakfast X00I
mka bacon -j$(nproc)
```

## Source trees

- **Android** — [Device tree](https://github.com/swiftxzs/android_device_asus_X00I) · [Vendor blobs](https://github.com/swiftxzs/proprietary_vendor_asus_X00I)
- **Kernel** — [Linux kernel](https://github.com/swiftxzs/kernel_msm-4.19) · [Board configuration](https://github.com/swiftxzs/kernel_devicetree_xiaomi-msm8937)
- **Drivers** — [Touch and fingerprint](https://github.com/swiftxzs/kernel_techpack_xiaomi-msm8937) · [Audio](https://github.com/swiftxzs/kernel_techpack_audio-legacy) · [Camera](https://github.com/swiftxzs/kernel_techpack_camera-legacy)
- **Documentation** — [Porting guide](https://github.com/swiftxzs/zenfone4max-4.19-port)

<details>
<summary>Branches and X00I changes</summary>

[**android_device_asus_X00I**](https://github.com/swiftxzs/android_device_asus_X00I) · `mithorium-4.19`

X00I device tree rebased onto `mithorium-common`: System-as-Root & `cache`-as-`/vendor` partition layout, FBE v2 (`inlinecrypt`), `X00IFrameworksResOverlay` (5000 mAh power profile), `qcom-tpd.kl` & headset keylayouts, `vendor.prop`, and Goodix `gx_fpd` Enforcing SELinux/VINTF bring-up.

[**proprietary_vendor_asus_X00I**](https://github.com/swiftxzs/proprietary_vendor_asus_X00I) · `mithorium-4.19`

Conflict-free X00I proprietary blobs extracted from ASUS Pie (zero overlap with `mithorium-common`): 3-camera `QCamera` + ArcSoft stack, 41-sensor SSC HAL (`sensors.qti`), Goodix `gx_fpd`, GateKeeper/Keystore, and Adreno `a530` firmware.

[**kernel_msm-4.19**](https://github.com/swiftxzs/kernel_msm-4.19) · `mithorium/a13/master`

Linux `4.19.325-cip138-st22` kernel with `x00i_defconfig`: Clang 14 ThinLTO, TCP BBR, `fq`/`fq_codel`, WireGuard 1.0, exFAT, ZSTD + ZRAM writeback, `HZ_250`, power-efficient workqueues, and stripped unused drivers/debug overhead.

[**kernel_devicetree_xiaomi-msm8937**](https://github.com/swiftxzs/kernel_devicetree_xiaomi-msm8937) · `dts/mi8937/4.19/master`

Custom `x00i/` board DTS: PMI8950 battery/charging, clean `audio.dtsi` (dropped unused `wsa881x`/`tasha`), Goodix GT917D 400 kHz I2C + all 8 TLMM pinctrl states + 3-key capacitive map (`Back`/`Recents`), and `pstore`/`ramoops`.

[**kernel_techpack_xiaomi-msm8937**](https://github.com/swiftxzs/kernel_techpack_xiaomi-msm8937) · `techpack/mi8937/4.19/master`

Out-of-tree MSM8937 board drivers: Goodix `gt9xx-mi8937` touchscreen with X00I `BTN_TOUCH` reporting and Goodix fingerprint (`goodix_fp-santoni`).

[**kernel_techpack_audio-legacy**](https://github.com/swiftxzs/kernel_techpack_audio-legacy) · `audio/4.19/mithorium/master`

Legacy MSM8937 WCD/ASoC audio kernel driver stack for `msm8952-snd-card-mtp`.

[**kernel_techpack_camera-legacy**](https://github.com/swiftxzs/kernel_techpack_camera-legacy) · `camera/LA.UM.8.6.r1-05300-89xx.0/4.19/mithorium`

Legacy MSM8937 V4L2/ISP camera kernel driver stack supporting X00I's 3 sensors (`ov16880` rear/front + `ov5675` wide-angle).

[**zenfone4max-4.19-port**](https://github.com/swiftxzs/zenfone4max-4.19-port) · `main`

Companion repo: `default.xml` kernel manifest, `x00i-mithorium.xml` ROM manifest, symlink/repack scripts, and porting docs.

</details>

## Reporting problems

[Open an issue](https://github.com/swiftxzs/LineageOS_X00I/issues/new/choose) with your ROM build, phone model, previous ASUS firmware and recovery. Attach a logcat if you can, with phone numbers, IMEI and account details removed.

## License

The guide and manifest in this repository use the [MIT License](LICENSE). The ROM, kernel, source trees and vendor blobs keep their own licenses.

## Credits

- [**LineageOS**](https://github.com/LineageOS) — LineageOS 18.1 & ongoing community security backports
- [**Mi-Thorium**](https://github.com/Mi-Thorium) ([@me-cafebabe](https://github.com/me-cafebabe) & contributors) — `mithorium-common`, Linux 4.19 MSM8937 kernel/techpacks, and CAF `LA.UM.9.6.x` HALs & GPU blobs
- [**SebaUbuntu**](https://github.com/SebaUbuntu) — Original X00I device tree, Lineage Recovery, and vendor bring-up
- [**CIP Project**](https://www.cip-project.org/) — Linux 4.19-cip LTS security backports
- **ASUS & Qualcomm CAF** — Stock X00I firmware and MSM8937 platform support
