![LineageOS 18.1 for ASUS ZenFone 4 Max and 4 Max Pro (X00I) · Unofficial Android 11](banner.svg)

**[Releases](https://github.com/swiftxzs/LineageOS_X00I/releases)**　 [Install](#flashing)　 [Update](#updating)　 [Build](#building)　 [Source](#source-trees)

**ZC554KL** (`X00I` / `X00ID`) · Linux `4.19.325` with ThinLTO · Mi-Thorium vendor

## Hardware status

**Working** · Dual SIM, mobile data, Wi-Fi, Bluetooth, GPS, audio, all three cameras, fingerprint unlock, navigation keys, charging and 41/41 sensors.

<details>
<summary>Hardware, kernel and patch levels</summary>

| Component | Reported working |
| :--- | :--- |
| Cellular | Dual SIM, radio and mobile data |
| Connectivity | Wi-Fi, Bluetooth and GPS/GNSS |
| Cameras | 16 MP rear, rear wide-angle and front camera |
| Audio | Speaker, earpiece, microphone and headset buttons |
| Fingerprint and keys | Goodix fingerprint reader, Home, Back and Recents |
| Sensors | All 41 sensors, including accelerometer, gyroscope, compass, light and proximity |
| Battery | PMI8950 charging and a 5,000 mAh power profile |

**Patch levels** · Android `2026-12-05` (community backports) · Vendor `2020-03-05`

| Component | Details |
|---|---|
| **Device** | ASUS ZenFone 4 Max / 4 Max Pro (`X00I` / `X00ID` / `ZC554KL`, MSM8937 + PMI8950) |
| **OS** | LineageOS 18.1 (Android 11, System-as-Root, VINTF `COMPATIBLE`) |
| **Kernel** | `4.19.325-cip136-st20-phoenix` — Clang 14 + ThinLTO + LLD, BBR, WireGuard 1.0, exFAT, ZSTD ZRAM, `HZ_250` |
| **CAF HALs** | Audio / Display / Media `LA.UM.9.6.4.r2-04300-89xx.QSSI13r2.0` · Adreno `LA.UM.9.6.3.r1-06200-89xx.0` |
| **Radio / GNSS** | `mithorium-common-4.19` (`IRadio@1.5`, `IImsRadio@1.6`, `IGnss@2.1`) |
| **Baseband** | `MPSS.JO.3.1-00138-8937_GENNS_PACK-3` |
| **Fingerprint** | Goodix `gx_fpd` · `IBiometricsFingerprint@2.1` |
| **Sensors** | BMI160 accelerometer and gyroscope · AK09911 compass · LTR578 light and proximity |

</details>

## Flashing

Start with stock **ASUS Android 9 Pie `16.0200.1907.28`** on the ZC554KL. You’ll need an unlocked bootloader, SebaUbuntu’s Lineage Recovery (recommended) or TWRP, and ADB on your computer.

> [!WARNING]
> Back up your files off the phone before unlocking or formatting. A clean install erases your data.
>
> Never flash Xiaomi firmware partitions (`modem`, `tz`, `rpm`, `sbl1`, `aboot`) on the X00I.

### Clean install

Get the X00I ROM ZIP from [Releases](https://github.com/swiftxzs/LineageOS_X00I/releases) when available. Hold **Power + Volume Down** to enter recovery.

| Step | Lineage Recovery | TWRP |
| :--- | :--- | :--- |
| 1. Format data | Factory reset → Format data/factory reset → Format data | Wipe → Format Data → type `yes`, then wipe Dalvik and System |
| 2. Start sideload | Apply update → Apply from ADB | Advanced → ADB Sideload |

Connect over USB. From the download folder, run this command with the exact ZIP filename.

```bash
adb sideload lineage-18.1-20261218-UNOFFICIAL-X00I.zip
```

Lineage Recovery may warn about the unofficial `testkey` signature. Only select **Yes** if you trust the source and have verified the package.

For Google apps (ARM64, Android 11), start sideload again and send the GApps ZIP **before the first boot**. Then select **Reboot system now**.

### Updating

Check the release notes and back up your data. For the same ROM, **skip formatting**. Start at step 2, sideload the new ZIP and reboot.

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

[Device tree](https://github.com/swiftxzs/android_device_asus_X00I) · [Vendor blobs](https://github.com/swiftxzs/proprietary_vendor_asus_X00I) · [Linux kernel](https://github.com/swiftxzs/kernel_msm-4.19) · [Board configuration](https://github.com/swiftxzs/kernel_devicetree_xiaomi-msm8937) · [Touch and fingerprint](https://github.com/swiftxzs/kernel_techpack_xiaomi-msm8937) · [Audio](https://github.com/swiftxzs/kernel_techpack_audio-legacy) · [Camera](https://github.com/swiftxzs/kernel_techpack_camera-legacy) · [Porting guide](https://github.com/swiftxzs/zenfone4max-4.19-port)

<details>
<summary>Branches and X00I changes</summary>

[**android_device_asus_X00I**](https://github.com/swiftxzs/android_device_asus_X00I) · `mithorium-4.19`

X00I device tree rebased onto `mithorium-common`: System-as-Root & `cache`-as-`/vendor` partition layout, `X00IFrameworksResOverlay` (5000 mAh power profile), `qcom-tpd.kl` & headset keylayouts, `vendor.prop`, and Goodix/VINTF bring-up.

[**proprietary_vendor_asus_X00I**](https://github.com/swiftxzs/proprietary_vendor_asus_X00I) · `mithorium-4.19`

Conflict-free X00I proprietary blobs extracted from ASUS Pie (zero overlap with `mithorium-common`): 3-camera `QCamera` + ArcSoft stack, 41-sensor SSC HAL (`sensors.qti`), Goodix `gx_fpd`, GateKeeper/Keystore, and Adreno `a530` firmware.

[**kernel_msm-4.19**](https://github.com/swiftxzs/kernel_msm-4.19) · `mithorium/a13/master`

Linux `4.19.325-cip136-st20` kernel with `x00i_defconfig`: Clang 14 ThinLTO, TCP BBR, `fq`/`fq_codel`, WireGuard 1.0, exFAT, ZSTD + ZRAM writeback, `HZ_250`, power-efficient workqueues, and stripped unused drivers/debug overhead.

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

## Credits

- [**LineageOS**](https://github.com/LineageOS) — LineageOS 18.1 & ongoing community security backports
- [**Mi-Thorium**](https://github.com/Mi-Thorium) ([@me-cafebabe](https://github.com/me-cafebabe) & contributors) — `mithorium-common`, Linux 4.19 MSM8937 kernel/techpacks, and CAF `LA.UM.9.6.x` HALs & GPU blobs
- [**SebaUbuntu**](https://github.com/SebaUbuntu) — Original X00I device tree, Lineage Recovery, and vendor bring-up
- [**CIP Project**](https://www.cip-project.org/) — Linux 4.19-cip LTS security backports
- **ASUS & Qualcomm CAF** — Stock X00I firmware and MSM8937 platform support
