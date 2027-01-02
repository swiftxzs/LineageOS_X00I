[Back to downloads](README.md#downloads)

# Build LineageOS 18.1 for X00I

Clone this repository and replace `/path/to/LineageOS_X00I` below with its absolute path. On Linux, install `repo`, Git LFS and `curl` before syncing the [X00I manifest](local_manifests/x00i-18.1.xml).

```bash
mkdir -p ~/lineage-18.1 && cd ~/lineage-18.1
repo init -u https://github.com/LineageOS/android.git -b lineage-18.1 --git-lfs
mkdir -p .repo/local_manifests
curl -fL https://raw.githubusercontent.com/swiftxzs/LineageOS_X00I/main/local_manifests/x00i-18.1.xml \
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

- **Android** — [Device tree](https://github.com/swiftxzs/android_device_asus_X00I) · [Vendor blobs](https://github.com/swiftxzs/proprietary_vendor_asus_X00I)
- **Kernel** — [Linux kernel](https://github.com/swiftxzs/kernel_msm-4.19) · [Board configuration](https://github.com/swiftxzs/kernel_devicetree_xiaomi-msm8937)
- **Drivers** — [Touch and fingerprint](https://github.com/swiftxzs/kernel_techpack_xiaomi-msm8937) · [Audio](https://github.com/swiftxzs/kernel_techpack_audio-legacy) · [Camera](https://github.com/swiftxzs/kernel_techpack_camera-legacy)
- **Documentation** — [Porting guide](https://github.com/swiftxzs/zenfone4max-4.19-port)

### Branches and X00I changes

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

## Credits

- [**LineageOS**](https://github.com/LineageOS) — LineageOS 18.1 & ongoing community security backports
- [**Mi-Thorium**](https://github.com/Mi-Thorium) ([@me-cafebabe](https://github.com/me-cafebabe) & contributors) — `mithorium-common`, Linux 4.19 MSM8937 kernel/techpacks, and CAF `LA.UM.9.6.x` HALs & GPU blobs
- [**SebaUbuntu**](https://github.com/SebaUbuntu) — Original X00I device tree and vendor bring-up
- [**CIP Project**](https://www.cip-project.org/) — Linux 4.19-cip LTS security backports
- **ASUS & Qualcomm CAF** — Stock X00I firmware and MSM8937 platform support
