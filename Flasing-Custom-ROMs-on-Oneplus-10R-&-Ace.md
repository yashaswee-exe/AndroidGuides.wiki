## Prerequisites
### OnePlus Ace
> You should have latest ColorOS (and not OxygenOS).

If you have OnePlus Ace with OxygenOS installed, you need to follow the below mentioned steps before you flash the custom ROM. If you have OxygenOS 14/13, then you need to rollback to OxyegnOS 12 and switch back to ColorOS 12.
* Download OOS rollback zip. [80W](https://devuploads.com/ivyekbxjso9b) | [150](https://devuploads.com/chz4li9olmjw) | [Support Chat](https://t.me/OnePlus10ROfficial)
* Once you are on OOS12, download COS12 zip from [here](https://gauss-opexcostauto-cn.allawnfs.com/remove-ba833e98d1f98b42e7e8713491e0b395/component-ota/22/04/26/fe4523b04cb8425fa808272e320cd5a6.zip) | [mirror](https://s175klg.storage.yandex.net/rdisk/f730e4bc458fe284fa3325214ce40a50031a71ad89bc8feddc1e349ea77ed5cf/67b48e28/fKqInKw3d7bLFOeFnMGnhOiH2TAb0nszdvC0wATF3RyESQxRyue1uBJujtVHiDdjneZLasvbHhiJbVAxSptM4-1YYi6dCwefQ9y5C1UO6Mur8npumZHI4midPdWhecNq?uid=0&filename=PGKM10_Rollback_to_COS12.zip&disposition=attachment&hash=ypYns8E9rCmUb6gJxSaCWo4/GGAusClsqLzg2sbCQ73KUWrsftmW93UHU30tzhokEkI0e0it/P53JjBKdrjFug%3D%3D%3A/PGKM10_Rollback_to_COS12.zip&limit=0&content_type=application%2Fzip&owner_uid=1130000068689454&fsize=7241194239&hid=78852246cb107fc3c04b5fcc152e92c3&media_type=compressed&tknv=v2&ts=62e6ace21da00&s=27de7f34b11fc486084b81a003df563f2be54ee24e9c54c7ebf025164813fe23&pb=U2FsdGVkX19E4strGGjdHHKo9t97wfnxRgTVRFayCQanm8D4cuWPlzPgx8fThRxM3YWazzkYTqEcE0zLY_SZ4pR5dEYcPR0dU652PR9MUuz8psBVqVBiPH5Xto7xM_w1) (copy-paste the URL into some downloader) and to switch to ColorOS, follow this [instructions](https://www.droidwin.com/how-to-install-indian-rom-on-chinese-oneplus-10-pro/)
* After you have installed ColorOS 12 then lock the bootloader.
* Update to the latest ColorOS 14 and unlock bootloader again.
* Now you have a fully working bootloader.
> All necessary instructions and files can be found in the group [OnePlus 10R/ACE](https://t.me/OnePlus10ROfficial)

### OnePlus 10R (80W and 150W)
> The latest OxygenOS 14 firmware `CPH2423/CPH2411 14.0.0.640(EX01) or above OOS14 only` installed.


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

> Make sure you have removed your google account & PIN/password.

#### Method #1: Via a flashing tool

![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20250217_021417_780.jpg)

* Connect the phone in the fastboot mode:
``` bash
adb reboot bootloader
```


* Verify that your device is recognized in fastboot by checking for its serial number.
``` bash
fastboot devices
```

* Download and set up the flashing tool from [here](https://devuploads.com/zwmrmymn74kn
).

* Open the tool and navigate to the `Firmware Unpacker` section.


* Select the custom ROM zip / full stock ROM ZIP file (not an incremental update) that you want to flash.

* In the Mode section, select Full, and then click Press to Unpack to extract the firmware.

* After unpacking, go to the `Firmware Flasher` section.

* Click on Press to Flash and carefully follow the on-screen instructions during the flashing process.

* You should see a `Flashing Complete` prompt.

* If you are doing a dirty flash(updating ROM), click on the reboot button. If you are doing a clean flash, on your phone select English and format data.

* Reboot and you are done.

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

## Rooting & hiding root
* Download & install KernelSU apk from [here](https://github.com/tiann/KernelSU/releases).

* Use the boot.img that you used for the ROM installation.

* Patch the boot.img using KSU app by clicking on "Click to install".

* Move the patched boot.img to PC and flash the patched it from fastboot, using the following commands: <br/>
``` bash
fastboot flash --slot=all boot boot.img
```

* To boot back to the system and you are rooted.
``` bash
fastboot reboot 
```


## To fix integrity and/or fix root detection follow [this guide](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-integrity-and-root-detection).

