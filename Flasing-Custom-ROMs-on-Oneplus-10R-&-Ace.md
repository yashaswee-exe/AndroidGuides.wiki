## Prerequisites
### OnePlus Ace
> You should have latest ColorOS 14(and not OxygenOS).

If you have OnePlus Ace with OxygenOS installed, you need to follow the below mentioned steps before you flash the custom ROM. If you have OxygenOS 14/13, then you need to rollback to OxyegnOS 12 and switch back to ColorOS 12.
* Download OOS12 rollback zip from [here](https://devuploads.com/chz4li9olmjw) | [Support Chat](https://t.me/OnePlus10ROfficial)
* Once you are on OOS12, download COS12 zip from [here](https://gauss-opexcostauto-cn.allawnfs.com/remove-ba833e98d1f98b42e7e8713491e0b395/component-ota/22/04/26/fe4523b04cb8425fa808272e320cd5a6.zip) | [mirror](https://disk.yandex.ru/d/27nxrCYcPfiDbw/Rollback_2411_2423_PGKM10/PGKM10_Rollback_to_COS12.zip) and to switch to ColorOS, follow these [instructions](https://www.droidwin.com/how-to-install-indian-rom-on-chinese-oneplus-10-pro/).
* After you have installed ColorOS 12 then lock the bootloader.
* Update to the latest ColorOS 14 and unlock bootloader again.
* Now you have a fully working bootloader.
> All necessary instructions and files can be found in the group [OnePlus 10R/ACE](https://t.me/OnePlus10ROfficial)

### OnePlus 10R (80W and 150W)
> The latest OxygenOS 14 firmware `CPH2423/CPH2411 14.0.0.640(EX01) or above OOS14 only` installed. If you are on OOS15, you will have to rollback to OOS14 as of now.


***


## Unlocking the bootloader

> Make sure you have removed your google account & PIN/password.

1. Download [Google's platform-tools](https://developer.android.com/tools/releases/platform-tools?hl=en#downloads), extract it in C drive.
2. Enable OEM Unlocking & UBB debugging from phone's developers options.
3. Connect your device to PC, and open cmd in the platform tools folder by typing cmd in the address bar.
4. Run the following command and approve USB debugging prompt on your device. [If you are not getting an output then update your adb drivers]
```bash
adb devices
```

5. Run the below command to boot your phone into fastboot mode. After running the command you'll see a black screen with fastboot mode written in very small font.
``` bash
adb reboot bootloader
```

6. Run the below command to check if your device is getting detected in fastboot mode or not.
``` bash
fastboot devices
```
If the command is not giving any output/ is waiting for device then you need to [update your fastboot drivers](https://t.me/fix_fastboot_drivers) 
7. Run the below command to unlock the bootloader.
``` bash
fastboot flashing unlock
```
8. Run the below command to reboot your device after unlocking.
``` bash
fastboot reboot
```
9. Setup the device and perform the above Step2 again.


***

## Let's start
### Requirements
* Unlocked bootloader and USB debugging enabled from the developer options. 
* `latest ROM.zip` for 10R/Ace available [here](https://t.me/Updates10R).
* Make sure you have removed your google account & PIN/password.

#### Method #1: Via a flashing tool
> If reverting back to stock OS. Use the following firmware to switch.
> * OxygenOS: Download the latest firmware available from [Oxygen Updater ](https://play.google.com/store/apps/details?id=com.arjanvlek.oxygenupdater) app.
> * ColorOS: Download the COS15 firmware from [this mirror link](https://disk.yandex.ru/d/27nxrCYcPfiDbw/Color%20OS%20%20PGKM10/(Color%20OS%2015)%209dc2d5c5e1c04607ac3ffb83c1f255b0.zip).

* Download and set up the flashing tool from [here](https://t.me/gt3neo5hub/521/358384) OR [here](https://devuploads.com/zwmrmymn74kn)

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

#### Method #02: Manual process via adb sideload 
* If not already provided, dump ROM.zip using payload dumper or MT File Manager to get `boot.img`, `dtbo.img`, `vendor_boot.img` 
* Reboot to bootloader <br/>
``` bash
adb reboot bootloader
```

* Flash LineageOS recovery<br/>
``` bash
fastboot flash --slot=all boot boot.img
```
``` bash
fastboot flash --slot=all dtbo dtbo.img
```
``` bash
fastboot flash --slot=all vendor_boot vendor_boot.img
```

* Reboot to recovery
``` bash
fastboot reboot recovery
```

* Skip this if you are dirty flashing. Do a factory reset: Factory Reset > Format data / factory reset
* Sideload the LineageOS.zip package: (Apply Update -> Apply from ADB)
``` bash
adb sideload lineage-packagename.zip
```

* Reboot to System
--- 
* ### Troubleshooting

| Problem | What to try |
|---|---|
| `fastboot devices` shows nothing | Install or update the USB driver, try another cable or USB port, and use a USB 2.0 port if available |
| `adb devices` shows `unauthorized` | Revoke USB debugging authorizations in Developer options, then reconnect and accept the prompt |
| `waiting for any device` | Phone isn't in fastboot mode, or the driver is missing |
| `FAILED (remote: 'Flashing Unlock is not allowed')` | OEM unlocking is off, greyed out, or blocked by the carrier |

---