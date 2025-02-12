## Requirements
The latest Android 14 firmware (14.0.0.640(EX01)+ ), an [unlocked bootloader](https://service.oneplus.com/in/search/search-detail?id=op588) (Skip all steps related to get an unlock_token.bin and use fastboot flashing unlock) and USB debugging enabled from developer options. The latest LineageOS.zip package and boot, dtbo and vendor_boot .img files for pickle available [here](https://github.com/Oneplus-10R/releases/releases). The latest version of [Google's platform-tools](https://developer.android.com/tools/releases/platform-tools?hl=en#downloads) and a computer.


***

## Let's start
* Reboot to bootloader
`adb reboot bootloader`

* Flash LineageOS recovery
`fastboot flash --slot=all boot boot.img`
`fastboot flash --slot=all dtbo dtbo.img`
`fastboot flash --slot=all vendor_boot vendor_boot.img`

* Reboot to recovery
`fastboot reboot recovery`

* Do a factory reset (Factory Reset > Format data / factory reset) Sideload the LineageOS.zip package (Apply Update -> Apply from ADB)
`adb sideload lineage-packagename.zip`

* Reboot to System