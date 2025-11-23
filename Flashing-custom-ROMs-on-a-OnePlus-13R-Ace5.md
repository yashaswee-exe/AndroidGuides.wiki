## 🚨 Prerequisites
> I or the ROM developers are not responsible if you brick your device. You are solely responsible. ✌️

1. Backup all your data to an external source. All your data will be wiped.
2. If you are coming from OOS/COS you need to use regional/super flasher (here) to flash oos/cos on both slots. If you are not comfortable with this, local install the current firmware version.
3. Download the custom rom.zip.
4. Dump the zip to get the individual img files, if not already provided by the developer.
* >If it's a fastboot ROM, you can just extract the zip and get the img files directly but if it's a recovery ROM you need to extract the zip and dump the payload.bin > [follow this guide](https://xdaforums.com/t/guide-how-to-extract-img-boot-img-etc-from-payload-bin-using-payload-dumper-go.4468781/).

## ⚠️ Recovery Builds
### Fresh install/ Clean flashing:
1. Get the boot, init_boot, vendor_boot and recovery.img (& super_empty for Ace5 users - [here](https://sourceforge.net/projects/giulia/files/images/super_empty.img/download)) from the dumped img files.
2. Connect to PC.
3. Reboot to Fastboot - Press Both Power_button_key + Vol_down_key
4. Flash the following partitions one by one:
* >fastboot flash boot boot.img
* >fastboot flash vendor_boot vendor_boot.img
* >fastboot flash init_boot init_boot.img
* >fastboot flash recovery recovery.img
* >fastboot flash super_empty super_empty.img (Ace5 only)

5. Reboot to recovery using "fastboot reboot recovery"
6. Select Wipe Data/factory Reset & Confirm
7. Select 'apply Update' From Adb
8. >adb sideload <drag-&-drop-rom.zip>
9. Select Wipe Data/factory Reset & Confirm
10. After Installation Complete, Reboot to System.

## ⚠️ Fastboot Builds
### Fresh install/ Clean flashing:
1. Download the fastboot ROM zip.
2. Reboot into fastboot (NOT fastbootd)
3. Get the boot, init_boot, vendor_boot and recovery.img (& super_empty for Ace5 users - [here](https://sourceforge.net/projects/giulia/files/images/super_empty.img/download)) from the dumped img files and flash:
* >fastboot flash boot boot.img
* >fastboot flash vendor_boot vendor_boot.img
* >fastboot flash init_boot init_boot.img
* >fastboot flash recovery recovery.img
* >fastboot flash super_empty super_empty.img (Ace5 only)
4. Flash the ROM using:
* >fastboot update -w <drag-&-drop-rom.zip>
5. The phone should reboot into the OS when the installation is done.

## ⚙️ OTA updating/ Dirty flashing:
> If the custom ROM supports local install, you can do that from Settings > System Update > local install.

If not,
1. Reboot to recovery
2. Apply update > Apply from ADB
3. Open command prompt & sideload rom using command <br/>
* >adb sideload <drag-&-drop-rom.zip>
4. Reboot.

***