[Back to downloads](README.md#downloads)

# X00I hardware and software

## What works

| Hardware | Tested features |
| :--- | :--- |
| Network | Dual SIM, mobile data, Wi-Fi, Bluetooth and GPS |
| Cameras | 16 MP rear, wide-angle rear and front |
| Audio | Speaker, earpiece, microphone and headset buttons |
| Controls | Goodix & FocalTech fingerprint readers, Goodix & FT5436 touchscreens, Home, Back and Recents |
| LED | Dual Red/Green charging & notification LED (solid green when full) |
| Sensors | All 41, including motion, compass, light and proximity |
| Security | SELinux Enforcing, `user` build (signed), PIN/Pattern lock, FBE v2 encryption on F2FS/ext4 |
| Storage & Memory | F2FS `/data` (with ext4 dirty-flash support), LZ4 SquashFS `/vendor`, 2 GB ZSTD ZRAM, FUSE passthrough |
| Battery | PMI8950 charging, 5,000 mAh power profile and real-zone thermal config |

## Security patches, kernel and drivers

**Patch levels** · Android `2026-12-05` (backported — LineageOS 18.1 community backports on AOSP `2024-02-05` base) · Vendor `2020-03-05` (carried over from `asus/msm8937-common` `X00PD` Android 10; combines ASUS X00I Pie `16.0200.1907.28` board blobs and Mi-Thorium CAF `LA.UM.9.6.x` platform blobs)

| Component | Details |
|---|---|
| **Device** | ASUS ZenFone 4 Max / 4 Max Pro (`X00I` / `X00ID` / `ZC554KL`, dual-DTB `MSM8937` + `MSM8917`, `PMI8950`) |
| **OS** | LineageOS 18.1 (Android 11, **`user` build**, **SELinux Enforcing**, System-as-Root, F2FS/ext4 FBE v2, LZ4 `/vendor`, native VINTF `COMPATIBLE`) |
| **Kernel** | `4.19.325-cip138-st22-phoenix` — Clang 14 ThinLTO + LLD (`-mcpu=cortex-a53`), PSI LMKD, FUSE passthrough/BPF, `SECURITYFS`, `CONFIG_DEBUG_FS=n`, BBR, WireGuard 1.0, exFAT, ZSTD ZRAM, `HZ_250`, debloated |
| **CAF HALs** | Audio / Display / Media `LA.UM.9.6.4.r2-04300-89xx.QSSI13r2.0` · Adreno `LA.UM.9.6.3.r1-06200-89xx.0` |
| **Radio / GNSS** | `mithorium-common-4.19` (`IRadio@1.5`, `IImsRadio@1.6`, `IGnss@2.1`) |
| **Baseband** | `MPSS.JO.3.1-00138-8937_GENNS_PACK-3` |
| **Display & Touch** | `ili9881c`, `ili9885`, and `hx8394f` panels · Goodix `gt9xx` and FocalTech `ft5436` touchscreens |
| **Fingerprint** | Goodix `gx_fpd` and FocalTech `focal_fp` · `IBiometricsFingerprint@2.1` |
| **Sensors** | BMI160 accelerometer and gyroscope · AK09911 compass · LTR578 light and proximity |
