
## Requirements:
- Root access ([GhostLofk](https://github.com/YuKongA/ghostlock-app) or KernelSu/Magisk)
- Termux
- `abl.img` and `engineering_cdt.img`. You need to extract these from the last stable version that had fastboot mode working.

Steps:
1. Identify the active slot:

su

getprop ro.boot.slot_suffix

Make a note of whether it is `_a` or `_b`.
2. Transfer the files to your phone (to `/sdcard/`).
3. Flash the files (replace `_a` with your current active slot):

su

blockdev --setrw /dev/block/by-name/abl_a

blockdev --setrw /dev/block/by-name/engineering_cdt_a

dd if=/sdcard/abl.img of=/dev/block/by-name/abl_a bs=4M conv=fsync

dd if=/sdcard/engineering_cdt.img of=/dev/block/by-name/engineering_cdt_a bs=4M conv=fsync

sync

reboot bootloader