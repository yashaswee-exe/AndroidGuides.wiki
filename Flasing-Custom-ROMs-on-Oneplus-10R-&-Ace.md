## Requirements
### OnePlus Ace
If you have OnePlus Ace with OxygenOS installed, you need to follow the below mentioned steps before you flash the custom ROM.
* If you have OxygenOS 14/13, then you need to rollback to OxyegnOS 12 and switch back to ColorOS 12.
* Download OOS rollback zip from the [support chat's](https://t.me/OnePlus10ROfficial) notes.
* Once you are on OOS12, download COS12 zip from [here](https://yun.daxiaamu.com/OnePlus_Roms/%E4%B8%80%E5%8A%A0OnePlus%20Ace/) and to switch to ColorOS, follow this [instruction](https://www.droidwin.com/how-to-install-indian-rom-on-chinese-oneplus-10-pro/) | [Video Tutorial](https://youtu.be/qEVnZ-S8ilc)
* After you have installed ColorOS 12 then lock the bootloader.
* Update to the latest ColorOS 14 and unlock bootloader again.
* Now you have a fully working bootloader.
> All necessary instructions and files can be found in the group [OnePlus 10R/ACE](https://t.me/OnePlus10ROfficial)

### OnePlus 10R (80W and 150W)
The latest Android 14 firmware `CPH2423/CPH2411 14.0.0.640(EX01)`, an [unlocked bootloader](https://service.oneplus.com/in/search/search-detail?id=op588) (Skip all steps related to get an unlock_token.bin and use fastboot flashing unlock) and USB debugging enabled from developer options. The latest LineageOS.zip package and boot, dtbo.img and vendor_boot.img files for pickle available [here](https://github.com/Oneplus-10R/releases/releases). The latest version of [Google's platform-tools](https://developer.android.com/tools/releases/platform-tools?hl=en#downloads) and a computer.


***

## Let's start
* Reboot to bootloader <br/>
`adb reboot bootloader`

* Flash LineageOS recovery<br/>
`fastboot flash --slot=all boot boot.img`<br/>
`fastboot flash --slot=all dtbo dtbo.img`<br/>
`fastboot flash --slot=all vendor_boot vendor_boot.img`

* Reboot to recovery <br/>
`fastboot reboot recovery`

* Do a factory reset: Factory Reset > Format data / factory reset
* Sideload the LineageOS.zip package: (Apply Update -> Apply from ADB)
`adb sideload lineage-packagename.zip`

* Reboot to System

***
