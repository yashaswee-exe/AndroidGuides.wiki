## Credits
> All credits goes to Jonas.

## Notes
You can use these flasher script to 
* Switch region.
* Restore the system in case of a soft-brick/bootloop.
* Update an unlocked device. (Recently, Oppo has blocked local install on unlocked devices)
* Revert back to Stock ROM from a custom /different region firmware.

## Getting started
* If you don't already have the flasher. Go through this [Flasher Builder Tool](https://github.com/koaaN/Flasher_Builder) and generate the flasher.
* At any point if it's saying "waiting for devices", you need to update your drivers.

## Lets start
1. Extract the super flasher zip. 

2. Reboot your phone into Fastboot mode:
```bash
adb reboot bootloader
```
3. Run the bat file Super_Flasher13R.bat

![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20250809_155832_881.jpg)

4. When Prompted select "English" as the language on phone, do not press any button after that.

![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/Screenshot_20250809-154127-display-18.png)

5. Hit enter on the terminal screen to continue flashing and wait for the flasher to finish installation.

6. Select "Format" when prompted to format the device

![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/Screenshot_20250809-154643-display-18.png)

7. Wait for the flasher to do it's job, and your phone should reboot on its own.

> [!Caution]
> If you are planning to lock the bootloader, make sure to local install the exact same version after booting into system. Then only run the following command:
```bash
fastboot flashing lock
```