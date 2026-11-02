> [!Warning]
> Oppo broke fastboot mode on CN devices running COS17, global (non CN) devices are fine. DON'T TRY TO LOCK THE BOOTLOADER AFTER FOLLOWING THIS, YOU'LL PROBABLY BRICK.

> [!Tip]
> If you are yet to update and planning on unlocking in the future, better unlock and then update to COS17.

> [!Note]
> If you don't have an unlocked bootloader, and already on COS17 CN, refer Option #2.

## Perquisites:
1. You had unlocked bootloader, before updating to COS17. 
2. `abl.img` and `engineering_cdt.img`. You need to extract these from the last stable version that had fastboot mode working.

https://roms.danielspringer.at/index.php?view=ota#ota-downloader

- Go to above link.
- Select device, very last OOS/COS16 version.
- Hit "Resolve OTA link"
- Scroll down, select the above mentioned img in the dropdown and "download image"

---- 

### Option #1: Using fastbootD and PC:
#### Steps:
1. Reboot your phone in fastbootD using adb, by using <br/>
`adb reboot fastboot`

2. Flash the img files, one by one <br/>
- `fastboot flash abl <drag-&-drop-img-file>`<br/>
- `fastboot flash engineering_cdt <drag-&-drop-img-file>`<br/>
![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20261028_024608_676.jpg)

3. `fastboot reboot` <br/>

#### Result:
![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20261028_024600_854.jpg)

----
### Option#2: Using only phone and root.
#### Requirements:
- Root access - [GhostLock](https://github.com/YuKongA/ghostlock-app) (You will have to check if your device supports this) or KernelSu/Magisk
- Termux

#### Steps:
1. Identify the active slot and make a note of whether it is `_a` or `_b`. Run the following commands in Termux:

- `su` <br/>
- `getprop ro.boot.slot_suffix`<br/> 

2. Rename the .img files as per your active slot by removing .img and adding _a/_b. So the files become, abl_a or abl_b and engineering_cdt_a or engineering_cdt_b.
3. Move the files to `/sdcard/`.
4. Flash the files using following commands, one by one <br/> 

> [!Important]
> Replace _* with _a/_b (as per Step 1) while running commands. <br/> 

- `su` <br/> 
- `blockdev --setrw /dev/block/by-name/abl_*` <br/> 
- `blockdev --setrw /dev/block/by-name/engineering_cdt_*` <br/> 
- `dd if=/sdcard/abl.img of=/dev/block/by-name/abl_* bs=4M conv=fsync` <br/> 
- `dd if=/sdcard/engineering_cdt.img of=/dev/block/by-name/engineering_cdt_* bs=4M conv=fsync` <br/> 
- `sync` <br/> 
- `reboot bootloader` <br/> 

----

#### Credits:
- 你的救星9008
- And other people who confirmed this is working.