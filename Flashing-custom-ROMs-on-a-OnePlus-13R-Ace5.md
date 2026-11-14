## 🚨 Prerequisites
> [!Important]
> I or the ROM developers are not responsible if you brick your device. You are solely responsible. ✌️

1. Backup all your data to an external source. All your data will be wiped.
2. Make sure to remove pin/password and logout of google accounts.
3. You should have same firmware on both slots. If you are coming from OOS/COS you can either use regional/super flasher [(here)](https://github.com/yashaswee-exe/AndroidGuides/wiki/SuperFlasher-script-for-OP13R-%7C-Ace5) to flash oos/cos on both slots. If you are not comfortable with this, local install the current firmware version.
4. Download the custom rom.zip.
5. Dump the zip to get the individual img files, if not already provided by the developer.
* >If it's a fastboot ROM, you can just extract the zip and get the img files directly but if it's a recovery ROM you need to extract the zip and dump the payload.bin > [follow this guide](https://xdaforums.com/t/guide-how-to-extract-img-boot-img-etc-from-payload-bin-using-payload-dumper-go.4468781/).
6. Make sure you are using the [latest platform tools](https://developer.android.com/tools/releases/platform-tools) for running adb/fastboot commands.

## ⚠️ Recovery Builds
### Method #1: adb sideload
#### Fresh install/ Clean flashing:
1. Get the boot, init_boot, vendor_boot and recovery.img (& super_empty for Ace5 users - [here](https://sourceforge.net/projects/giulia/files/images/super_empty.img/download)) from the dumped img files.
2. Connect to PC.
3. Reboot to Fastboot - Press Both Power_button_key + Vol_down_key
4. Flash the following partitions one by one:

```bash
fastboot flash boot boot.img
```
```bash
fastboot flash vendor_boot vendor_boot.img
```
```bash
fastboot flash init_boot init_boot.img
```
```bash
fastboot flash recovery recovery.img
```
```bash
fastboot wipe-super super_empty.img
```

5. Reboot to recovery using "fastboot reboot recovery"
6. Select Wipe Data/factory Reset & Confirm
7. Select 'apply Update' From Adb and execute
```bash
adb sideload 
```
And then <drag-&-drop-rom.zip> on the cmd window.

8. Select Wipe Data/factory Reset & Confirm
9. After Installation Complete, Reboot to System.

### Method #2: Via a flashing tool

* Download and set up the flashing tool from [here](https://t.me/gt3neo5hub/521/432865) (Always check if there is a newer version of the tool available)

* Video Tutorial: [Here](https://youtu.be/A64FokEjBmo?si=8ebX7RUUFYqlUT2v)

* Video Tutorial in Hindi: [Here](https://youtu.be/SPYDUkDz078?si=Ynk2BYH5--Gt8Wan)

![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20250217_021417_780.jpg)

1. Connect the phone in the fastboot mode:
``` bash
adb reboot bootloader
```

2. Verify that your device is recognized in fastboot by checking for its serial number.
``` bash
fastboot devices
```

3. Open the tool and navigate to the `Firmware Unpacker` section.

4. Select the custom ROM zip / full stock ROM ZIP file (not an incremental update) that you want to flash.

5. In the Mode section, select Full, and then click Press to Unpack to extract the firmware.

6. After unpacking, go to the `Firmware Flasher` section.

7. Click on Press to Flash and carefully follow the on-screen instructions during the flashing process.

8. You should see a `Flashing Complete` prompt.

9. If you are doing a dirty flash(updating ROM), click on the reboot button. If you are doing a clean flash, on your phone select English and format data.

10. Reboot and you are done.

---

## ⚠️ Fastboot Builds
### Fresh install/ Clean flashing:
1. Download the fastboot ROM zip.
2. Reboot into fastboot (NOT fastbootd)
3. Get the boot, init_boot, vendor_boot and recovery.img (& super_empty for Ace5 users - [here](https://sourceforge.net/projects/giulia/files/images/super_empty.img/download)) from the dumped img files and flash:
```bash
fastboot flash boot boot.img
```
```bash
fastboot flash vendor_boot vendor_boot.img
```
```bash
fastboot flash init_boot init_boot.img
```
```bash
fastboot flash recovery recovery.img
```
```bash
fastboot wipe-super super_empty.img
```

4. Flash the ROM using:
```bash
fastboot update -w <drag-&-drop-rom.zip>
```
5. The phone should reboot into the OS when the installation is done.

#### Troubleshooting:

| Problem | What to try |
|---|---|
| `fastboot devices` shows nothing | Install or update the USB driver, try another cable or USB port, and use a USB 2.0 port if available |
| `adb devices` shows `unauthorized` | Revoke USB debugging authorizations in Developer options, then reconnect and accept the prompt |
| `waiting for any device` | Phone isn't in fastboot mode, or the driver is missing |
| `FAILED (remote: 'Flashing Unlock is not allowed')` | OEM unlocking is off, greyed out, or blocked by the carrier |

2. IF YOU GET A FASTBOOT FLASH ERROR AND A BLACK SCREEN:
* Unplug your phone.
* Hold the power button + volume UP + volume DOWN for ~20 seconds, until your phone reboots into fastboot
* Try the fastboot update once again.

## ⚙️ OTA updating/ Dirty flashing:
> If the custom ROM supports local install, you can do that from Settings > System Update > local install.

If not,
1. Reboot to recovery
2. Apply update > Apply from ADB
3. Open command prompt & sideload rom using command <br/>
```bash
adb sideload 
```
<drag-&-drop-rom.zip> on the cmd window.

4. Reboot.

***