<div align="center">

# LineageOS 18.1 — ASUS ZenFone 4 Max (`X00I`)

![LineageOS](https://img.shields.io/badge/LineageOS-18.1_(Android_11)-167c80?style=for-the-badge&logo=lineageos&logoColor=white)
![Kernel](https://img.shields.io/badge/Kernel-4.19.325_ThinLTO-2e7d32?style=for-the-badge&logo=linux&logoColor=white)
![Security Patch](https://img.shields.io/badge/Security_Patch-2026--12--05-1565c0?style=for-the-badge&logo=android&logoColor=white)
![Device](https://img.shields.io/badge/Device-ASUS_X00I_/_X00ID-37474f?style=for-the-badge)

**Unofficial LineageOS 18.1** for **ASUS ZenFone 4 Max / 4 Max Pro (`ZC554KL`)**  
Linux `4.19.325-cip136-st20` (Clang 14 ThinLTO) · Mi-Thorium CAF `LA.UM.9.6.x` Vendor

[**⬇ Download Latest Release**](https://github.com/swiftxzs/LineageOS_X00I/releases/latest) · [**Flashing Guide**](#flashing) · [**Build from Source**](#building) · [**Credits**](#credits)

</div>

---

## Specs & Stack

| Component | Details |
|---|---|
| **Device** | ASUS ZenFone 4 Max / 4 Max Pro (`X00I` / `X00ID` / `ZC554KL`, MSM8937 + PMI8950) |
| **OS** | LineageOS 18.1 (Android 11, System-as-Root, VINTF `COMPATIBLE`) |
| **Security Patch** | Android `2026-12-05` *(community ASB backports)* · Vendor `2020-03-05` |
| **Kernel** | `4.19.325-cip136-st20-phoenix` — Clang 14 + ThinLTO + LLD, BBR, WireGuard 1.0, exFAT, ZSTD ZRAM, `HZ_250` |
| **CAF HALs** | Audio / Display / Media `LA.UM.9.6.4.r2-04300-89xx.QSSI13r2.0` · Adreno `LA.UM.9.6.3.r1-06200-89xx.0` |
| **Radio / GNSS** | `mithorium-common-4.19` (`IRadio@1.5`, `IImsRadio@1.6`, `IGnss@2.1`) |

## Hardware Status

- **RIL / Baseband / Mobile Data:** Working (`MPSS.JO.3.1-00138-8937_GENNS_PACK-3`, Dual-SIM)
- **Wi-Fi, Bluetooth, GPS/GNSS:** Working
- **Audio:** Working (speaker, earpiece, mic, headset jack buttons)
- **Cameras:** All 3 sensors registered & working (Rear 16MP, Front, Rear wide-angle)
- **Fingerprint & Keys:** Goodix `gx_fpd` + `IBiometricsFingerprint@2.1`, Home, Back, Recents all working out of the box
- **Sensors:** 41/41 hardware sensors working (BMI160 Accel/Gyro, AK09911 Compass, LTR578 Light/Proximity)
- **Battery & Charging:** 5000 mAh power profile overlay, PMI8950 charging

---

## Flashing

### Requirements
- Unlocked bootloader on `X00I` / `X00ID`
- Stock ASUS Android 9 Pie firmware (`16.0200.1907.28`)
  > **Do not flash Xiaomi firmware partitions** (`modem`, `tz`, `rpm`, `sbl1`, `aboot`) onto X00I.
- SebaUbuntu's Lineage Recovery (recommended) or TWRP

### Clean Install
1. Boot into **Recovery** (`Power + Volume Down`).
2. Wipe data:
   - **Lineage Recovery:** `Factory reset` → `Format data/factory reset` → `Format data`
   - **TWRP:** `Wipe` → `Format Data` (`yes`), then wipe `Dalvik` and `System`
3. Start sideload:
   - **Lineage Recovery:** `Apply update` → `Apply from ADB`
   - **TWRP:** `Advanced` → `ADB Sideload`
4. Flash from PC:
   ```bash
   adb sideload lineage-18.1-20261218-UNOFFICIAL-X00I.zip
   ```
   *(Tap **Yes** if Lineage Recovery warns about unofficial `testkey` signature verification.)*
5. *(Optional)* Sideload ARM64 Android 11 GApps before rebooting.
6. **Reboot system now.**

### Updating (Dirty Flash)
Boot into Recovery → `Apply update` → `Apply from ADB` → `adb sideload <new-zip>` → Reboot.

---

## Building

```bash
mkdir -p ~/lineage-18.1 && cd ~/lineage-18.1
repo init -u https://github.com/LineageOS/android.git -b lineage-18.1 --git-lfs
mkdir -p .repo/local_manifests
cp local_manifests/x00i-18.1.xml .repo/local_manifests/
repo sync -c --force-sync --no-clone-bundle --no-tags -j$(nproc)

source build/envsetup.sh
breakfast X00I
mka bacon -j$(nproc)
```

### Source Trees

| Repository | Branch | Role & What's Added for X00I |
|---|---|---|
| [**zenfone4max-4.19-port**](https://github.com/swiftxzs/zenfone4max-4.19-port) | `main` | Companion repo: `default.xml` kernel manifest, `x00i-mithorium.xml` ROM manifest, symlink/repack scripts, and porting docs |
| [**kernel_msm-4.19**](https://github.com/swiftxzs/kernel_msm-4.19) | `mithorium/a13/master` | Linux `4.19.325-cip136-st20` kernel with `x00i_defconfig`: Clang 14 ThinLTO, TCP BBR, `fq`/`fq_codel`, WireGuard 1.0, exFAT, ZSTD + ZRAM writeback, `HZ_250`, power-efficient workqueues, and stripped unused drivers/debug overhead |
| [**kernel_devicetree_xiaomi-msm8937**](https://github.com/swiftxzs/kernel_devicetree_xiaomi-msm8937) | `dts/mi8937/4.19/master` | Custom `x00i/` board DTS: PMI8950 battery/charging, clean `audio.dtsi` (dropped unused `wsa881x`/`tasha`), Goodix GT917D 400 kHz I2C + all 8 TLMM pinctrl states + 3-key capacitive map (`Back`/`Recents`), and `pstore`/`ramoops` |
| [**kernel_techpack_xiaomi-msm8937**](https://github.com/swiftxzs/kernel_techpack_xiaomi-msm8937) | `techpack/mi8937/4.19/master` | Out-of-tree MSM8937 board drivers: Goodix `gt9xx-mi8937` touchscreen with X00I `BTN_TOUCH` reporting and Goodix fingerprint (`goodix_fp-santoni`) |
| [**kernel_techpack_audio-legacy**](https://github.com/swiftxzs/kernel_techpack_audio-legacy) | `audio/4.19/mithorium/master` | Legacy MSM8937 WCD/ASoC audio kernel driver stack for `msm8952-snd-card-mtp` |
| [**kernel_techpack_camera-legacy**](https://github.com/swiftxzs/kernel_techpack_camera-legacy) | `camera/LA.UM.8.6.r1-05300-89xx.0/4.19/mithorium` | Legacy MSM8937 V4L2/ISP camera kernel driver stack supporting X00I's 3 sensors (`ov16880` rear/front + `ov5675` wide-angle) |
| [**android_device_asus_X00I**](https://github.com/swiftxzs/android_device_asus_X00I) | `mithorium-4.19` | X00I device tree rebased onto `mithorium-common`: System-as-Root & `cache`-as-`/vendor` partition layout, `X00IFrameworksResOverlay` (5000 mAh power profile), `qcom-tpd.kl` & headset keylayouts, `vendor.prop`, and Goodix/VINTF bring-up |
| [**proprietary_vendor_asus_X00I**](https://github.com/swiftxzs/proprietary_vendor_asus_X00I) | `mithorium-4.19` | Conflict-free X00I proprietary blobs extracted from ASUS Pie (zero overlap with `mithorium-common`): 3-camera `QCamera` + ArcSoft stack, 41-sensor SSC HAL (`sensors.qti`), Goodix `gx_fpd`, GateKeeper/Keystore, and Adreno `a530` firmware |

---

## Credits

- [**LineageOS**](https://github.com/LineageOS) — LineageOS 18.1 & ongoing community security backports
- [**Mi-Thorium**](https://github.com/Mi-Thorium) ([@me-cafebabe](https://github.com/me-cafebabe) & contributors) — `mithorium-common`, Linux 4.19 MSM8937 kernel/techpacks, and CAF `LA.UM.9.6.x` HALs & GPU blobs
- [**SebaUbuntu**](https://github.com/SebaUbuntu) — Original X00I device tree, Lineage Recovery, and vendor bring-up
- [**CIP Project**](https://www.cip-project.org/) — Linux 4.19-cip LTS security backports
- **ASUS & Qualcomm CAF** — Stock X00I firmware and MSM8937 platform support
