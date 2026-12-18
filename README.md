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
- **Manifest & Docs:** [swiftxzs/zenfone4max-4.19-port](https://github.com/swiftxzs/zenfone4max-4.19-port)
- **Kernel & DTS:** [kernel_msm-4.19](https://github.com/swiftxzs/kernel_msm-4.19) · [kernel_devicetree_xiaomi-msm8937](https://github.com/swiftxzs/kernel_devicetree_xiaomi-msm8937) · [techpack_xiaomi-msm8937](https://github.com/swiftxzs/kernel_techpack_xiaomi-msm8937) · [techpack_audio-legacy](https://github.com/swiftxzs/kernel_techpack_audio-legacy) · [techpack_camera-legacy](https://github.com/swiftxzs/kernel_techpack_camera-legacy)
- **Device & Vendor:** [android_device_asus_X00I](https://github.com/swiftxzs/android_device_asus_X00I) · [proprietary_vendor_asus_X00I](https://github.com/swiftxzs/proprietary_vendor_asus_X00I)

---

## Credits

- [**LineageOS**](https://github.com/LineageOS) — LineageOS 18.1 & ongoing community security backports
- [**Mi-Thorium**](https://github.com/Mi-Thorium) ([@me-cafebabe](https://github.com/me-cafebabe) & contributors) — `mithorium-common`, Linux 4.19 MSM8937 kernel/techpacks, and CAF `LA.UM.9.6.x` HALs & GPU blobs
- [**SebaUbuntu**](https://github.com/SebaUbuntu) — Original X00I device tree, Lineage Recovery, and vendor bring-up
- [**CIP Project**](https://www.cip-project.org/) — Linux 4.19-cip LTS security backports
- [**MisterZtr**](https://github.com/MisterZtr/LineageOS_gsi) — Release repo layout inspiration
- **ASUS & Qualcomm CAF** — Stock X00I firmware and MSM8937 platform support
