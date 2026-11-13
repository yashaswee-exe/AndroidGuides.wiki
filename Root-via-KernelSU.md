## Prerequisites
* Make sure your bootloader is unlocked.
* If you are facing issues while executing adb/fastboot commands, try updating the respective drivers.

## Let's start
* Download & install KernelSU apk from [here](https://github.com/tiann/KernelSU/releases).
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20250402_160541_917.jpg)

![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20250402_160543_524.jpg)


* Get the boot.img or init_boot.img of your current custom/stock ROM.

* Patch the boot.img using KSU app by clicking on "Click to install" and select the boot/init_boot.img.

![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20250402_161310_982.jpg)

* Move the patched boot.img from `Downloads` folder to PC and flash the patched it from fastboot, using the following commands: <br/>
``` bash
fastboot flash boot patched_boot.img
```
OR
``` bash
fastboot flash init_boot patched_init_boot.img
```

* To boot back to the system:
``` bash
fastboot reboot 
```
> You should be rooted now 😎


## To fix integrity and/or fix root detection follow [this guide](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-integrity-and-root-detection).

