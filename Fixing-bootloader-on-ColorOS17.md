## Perquisite:
> `abl.img` and `engineering_cdt.img`. You need to extract these from the last stable version that had fastboot mode working.

https://roms.danielspringer.at/index.php?view=ota#ota-downloader

- Ho to above link.
- Select device, last OOS/COS16 version.
- Hit "Resolve OTA link"
- Scroll down, select the above mentioned img in the dropdown and "download image"


### Using fastbootD and PC:
#### Steps:
1. Reboot your phone in fastbootD using adb, by using <br/>
`adb reboot fastboot`

2. Flash the img files <br/>
`fastboot flash abl <drag-&-drop-img-file>`<br/>
`fastboot flash engineering_cdt <drag-&-drop-img-file>`<br/>

3. `fastboot reboot` <br/>

----
### Using only phone and root.
#### Requirements:
- Root access - [GhostLock](https://github.com/YuKongA/ghostlock-app) (You will have to check if your device supports this) or KernelSu/Magisk
- Termux
- `abl.img` and `engineering_cdt.img`. You need to extract these from the last stable version that had fastboot mode working.

#### Steps:
1. Identify the active slot and make a note of whether it is `_a` or `_b`.<br/> 
`su` <br/>
`getprop ro.boot.slot_suffix`<br/> 


2. Rename the .img files as per your active slot by removing .img and adding _a/_b. So the files become, abl_a or abl_b and engineering_cdt_a or engineering_cdt_b.
3. Transfer these files to your phone to `/sdcard/`.
3. Flash the files using following commands, one by one <br/> 

`su` <br/> 
 <br/> 
`blockdev --setrw /dev/block/by-name/abl_a` <br/> 
 <br/> 
`blockdev --setrw /dev/block/by-name/engineering_cdt_a` <br/> 
 <br/> 
`dd if=/sdcard/abl.img of=/dev/block/by-name/abl_a bs=4M conv=fsync` <br/> 
 <br/> 
`dd if=/sdcard/engineering_cdt.img of=/dev/block/by-name/engineering_cdt_a bs=4M conv=fsync` <br/> 
 <br/> 
`sync` <br/> 
 <br/> 
`reboot bootloader` <br/> 