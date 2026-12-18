# LineageOS 18.1 (Unofficial) for ASUS ZenFone 4 Max / 4 Max Pro (`X00I` / `X00ID` / `ZC554KL`)

Unofficial **LineageOS 18.1 (Android 11)** builds for the **ASUS ZenFone 4 Max / 4 Max Pro** (`MSM8937` + `PMI8950`), powered by a custom **Linux 4.19.325-cip136-st20 (Clang 14 ThinLTO)** kernel and a **Mi-Thorium CAF (`LA.UM.9.6.x`)** vendor tree.

> **Latest Release:** See the [**Releases**](https://github.com/swiftxzs/LineageOS_X00I/releases) page to download the flashable ROM zip and SHA-256 checksum.

---

## Highlights

- **OS:** LineageOS 18.1 (Android 11, System-as-Root)
- **Android Security Update:** `2026-12-05` *(latest community LineageOS 18.1 ASB backports)*
- **Vendor Security Patch:** `2020-03-05`
- **Kernel:** `Linux 4.19.325-cip136-st20-phoenix` built with **Clang 14 + ThinLTO + LLD**
  - TCP **BBR** default congestion control, `fq` / `fq_codel`, **WireGuard 1.0.0**, **exFAT**, **ZSTD** + ZRAM writeback, `HZ_250`, power-efficient workqueues
- **Vendor / HALs:** Mi-Thorium (`mithorium-common`) + conflict-free ASUS X00I blobs
  - Audio / Display / Media HALs: `LA.UM.9.6.4.r2-04300-89xx.QSSI13r2.0`
  - Adreno GPU / EGL / Vulkan: `LA.UM.9.6.3.r1-06200-89xx.0`
  - Radio / IMS / GNSS: `mithorium-common-4.19` (`IRadio@1.5`, `IImsRadio@1.6`, `IGnss@2.1`)

## Verified Working Hardware

- Boot (System-as-Root) & Display (`mdss_mdp` + Adreno GPU / Hardware Composer)
- **Baseband / Dual-SIM RIL / IMS / Mobile Data** (`MPSS.JO.3.1-00138-8937_GENNS_PACK-3`, `IRadio@1.5`)
- **Wi-Fi** & **Bluetooth** & **GPS / GNSS** (`IGnss@2.1`)
- **Audio** (speaker, earpiece, microphone, headset button jack — `msm8952-snd-card-mtp`)
- **Camera** (all 3 cameras registered: Rear 16MP, Front, Rear wide-angle — `QCamera` + Snap)
- **Fingerprint & Capacitive Keys** (Goodix `gx_fpd` + `IBiometricsFingerprint@2.1`, Home, Back, Recents)
- **Sensors** (all 41 hardware sensors: Bosch BMI160 Accel/Gyro, AK09911 Compass, LiteOn LTR578 Light/Proximity)
- **Battery & Charging** (5000 mAh `X00IFrameworksResOverlay` power profile, PMI8950 charging)

---

## How to Flash

### Prerequisites
1. **Unlocked bootloader** on ASUS ZenFone 4 Max / 4 Max Pro (`X00I` / `X00ID` / `ZC554KL`).
2. **Stock ASUS Android 9 Pie firmware** (`16.0200.1907.28` or compatible Pie modem/TZ/aboot).
   > **WARNING:** Never flash Xiaomi firmware partitions (`modem`, `tz`, `rpm`, `sbl1`, `aboot`) onto an ASUS X00I. Keep stock ASUS Pie firmware.
3. **Custom Recovery:** SebaUbuntu's Lineage Recovery (recommended) or TWRP for `X00I`.
4. **PC with `adb` / Android Platform Tools** and the downloaded `lineage-18.1-*-UNOFFICIAL-X00I.zip`.

### Clean Flash (First Time / Coming from Another ROM)
1. Boot into **Recovery** (hold **Power + Volume Down**).
2. Wipe data:
   - **Lineage Recovery:** Tap **Factory reset** → **Format data/factory reset** → confirm **Format data**.
   - **TWRP:** Tap **Wipe** → **Format Data** → type `yes`, then wipe **Dalvik / ART Cache** and **System**.
3. Start **ADB Sideload**:
   - **Lineage Recovery:** Go back → **Apply update** → **Apply from ADB**.
   - **TWRP:** Go back → **Advanced** → **ADB Sideload** → swipe to start.
4. On your PC, flash the ROM zip:
   ```bash
   adb sideload lineage-18.1-20261218-UNOFFICIAL-X00I.zip
   ```
   *(If Lineage Recovery prompts **"Signature verification failed — Install anyway?"**, tap **Yes** — this is normal for unofficial `testkey`-signed builds.)*
5. *(Optional)* Flash GApps (ARM64, Android 11) via `adb sideload` before rebooting if desired.
6. Tap **Reboot system now**. First boot takes 1–3 minutes.

### Updating (Dirty Flash)
1. Boot into **Recovery**.
2. Start **Apply update → Apply from ADB** (no need to format data).
3. Run `adb sideload lineage-18.1-YYYYMMDD-UNOFFICIAL-X00I.zip`.
4. Reboot to system.

### Notes
- On boot, you may see a harmless `"There's an internal problem with your device"` dialog caused by Treble VINTF/fingerprint checks — simply tap **OK** to dismiss it.
- To customize hardware key actions (Back / Home / Recents), go to **Settings → System → Buttons**.

---

## Building from Source

### 1. Initialize LineageOS 18.1
```bash
mkdir -p ~/lineage-18.1 && cd ~/lineage-18.1
repo init -u https://github.com/LineageOS/android.git -b lineage-18.1 --git-lfs
```

### 2. Add the Local Manifest
```bash
mkdir -p .repo/local_manifests
cp local_manifests/x00i-mithorium.xml .repo/local_manifests/
```
*(Or fetch from [`swiftxzs/zenfone4max-4.19-port`](https://github.com/swiftxzs/zenfone4max-4.19-port).)*

### 3. Sync & Build
```bash
repo sync -c --force-sync --no-clone-bundle --no-tags -j$(nproc)
source build/envsetup.sh
breakfast X00I
mka bacon -j$(nproc)
```

---

## Source Repositories

| Repository | Purpose |
|---|---|
| [swiftxzs/zenfone4max-4.19-port](https://github.com/swiftxzs/zenfone4max-4.19-port) | Kernel port manifest, build docs & repacking tools |
| [swiftxzs/kernel_msm-4.19](https://github.com/swiftxzs/kernel_msm-4.19) | Linux 4.19.325-cip136-st20 kernel (`mithorium/a13/master`) |
| [swiftxzs/kernel_devicetree_xiaomi-msm8937](https://github.com/swiftxzs/kernel_devicetree_xiaomi-msm8937) | X00I board DTS (`dts/mi8937/4.19/master`) |
| [swiftxzs/kernel_techpack_xiaomi-msm8937](https://github.com/swiftxzs/kernel_techpack_xiaomi-msm8937) | MSM8937 techpack drivers (Goodix GT9xx, FP, etc.) |
| [swiftxzs/kernel_techpack_audio-legacy](https://github.com/swiftxzs/kernel_techpack_audio-legacy) | Legacy MSM8937 audio techpack |
| [swiftxzs/kernel_techpack_camera-legacy](https://github.com/swiftxzs/kernel_techpack_camera-legacy) | Legacy MSM8937 camera techpack |
| [swiftxzs/android_device_asus_X00I](https://github.com/swiftxzs/android_device_asus_X00I) | ASUS X00I device tree (`mithorium-4.19`) |
| [swiftxzs/proprietary_vendor_asus_X00I](https://github.com/swiftxzs/proprietary_vendor_asus_X00I) | Conflict-free X00I proprietary blobs (`mithorium-4.19`) |

---

## Credits

Huge thanks to all the teams and developers whose work made this port possible:

- [**LineageOS Team**](https://github.com/LineageOS) — LineageOS 18.1 base OS and ongoing community security backports
- [**Mi-Thorium**](https://github.com/Mi-Thorium) ([@me-cafebabe](https://github.com/me-cafebabe) & contributors) — `mithorium-common` device/vendor trees, Linux 4.19 MSM8937 kernel & techpacks, and CAF `LA.UM.9.6.x` HALs & Adreno graphics blobs
- [**SebaUbuntu**](https://github.com/SebaUbuntu) — Original ASUS ZenFone 4 Max (`X00I`) device tree, Lineage Recovery, vendor bring-up, Goodix fingerprint/audio/sensor configs
- [**Civil Infrastructure Platform (CIP)**](https://www.cip-project.org/) — Linux 4.19-cip long-term security backports
- [**MisterZtr**](https://github.com/MisterZtr/LineageOS_gsi) — Release repository layout inspiration
- [**ASUS**](https://www.asus.com/) & **Qualcomm CAF / CodeLinaro** — Stock X00I firmware and MSM8937 platform drivers
