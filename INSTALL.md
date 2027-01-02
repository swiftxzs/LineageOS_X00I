[Back to downloads](README.md#downloads)

# Install LineageOS 18.1 v4 on X00I

These instructions apply to the ASUS ZenFone 4 Max and 4 Max Pro (ZC554KL, X00I or X00ID). Check that you have ASUS Android 9 Pie firmware `16.0200.1907.28` and an unlocked bootloader.

> [!WARNING]
> Back up your files to a computer or external drive before unlocking or flashing. Formatting data erases your files.

Install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) and make sure `adb` and `fastboot` are on your `PATH`. Save the [v4 ROM ZIP](https://github.com/swiftxzs/LineageOS_X00I/releases/download/v2027.01.02-v4-lineage18.1/lineage-18.1-20270101-UNOFFICIAL-X00I.zip) to your PC. Leave it zipped and run the commands below from the download folder.

Already on v3 and keeping ext4? [Skip to the update instructions](#update-from-v3).

## Clean install

Use this for a first install, when switching from stock, an unencrypted build or full-disk encryption, or to switch to F2FS. For Google apps, also download an **ARM64 Android 11** GApps ZIP before starting.

### Install Lineage Recovery

The signed [recovery-v4.img](https://github.com/swiftxzs/LineageOS_X00I/releases/download/v2027.01.02-v4-lineage18.1/recovery-v4.img) includes the dual-DTB `4.19.325-cip138-st22` kernel and the ROM verification key for verification. Save it beside the ROM ZIP.

1. **Enter Fastboot.** Power off the phone. Hold **Power + Volume Up** until Fastboot appears, then connect the phone to your PC over USB.
2. **Check the connection.** Open a terminal in the folder containing `recovery-v4.img` and run:

   ```bash
   fastboot devices
   ```

   Continue only if you see your phone’s serial number followed by `fastboot`.

3. **Flash the recovery partition.** Wait for both transfer and write to report `OKAY`:

   ```bash
   fastboot flash recovery recovery-v4.img
   ```

4. **Boot straight into recovery.** Hold **Volume Down** while running the command below so Android doesn’t overwrite recovery on first boot:

   ```bash
   fastboot reboot
   ```

   Confirm that you see **Lineage Recovery** and **Apply update** before continuing.

### Format and install

1. In Lineage Recovery, select **Factory reset → Format data/factory reset → Format data**. Recovery creates an F2FS `/data` partition with FBE v2 inline encryption.
2. [Sideload the ROM](#sideload-the-rom).
3. If you want Google apps, repeat the sideload with the GApps ZIP **before the first boot**.
4. Select **Reboot system now**.

## Update from v3

Read the [v4 release notes](https://github.com/swiftxzs/LineageOS_X00I/releases/tag/v2027.01.02-v4-lineage18.1) first. **Do not format data** if you want to keep your files and ext4 partition.

1. Power off the phone and hold **Power + Volume Down** to enter Lineage Recovery.
2. [Sideload the ROM](#sideload-the-rom).
3. Select **Reboot system now**.

For other versions, check the [release notes](https://github.com/swiftxzs/LineageOS_X00I/releases) for clean install requirements.

## Sideload the ROM

Connect the phone to your PC over USB. In recovery, select **Apply update → Apply from ADB**, then run this command on your PC.

```bash
adb sideload lineage-18.1-20270101-UNOFFICIAL-X00I.zip
```

Wait for recovery to confirm that installation succeeded before continuing. If installing GApps, select **Apply update → Apply from ADB** again and substitute the GApps filename in the command.
