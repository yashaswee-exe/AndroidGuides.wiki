> [!Warning]
> This method is dead and reached EOL. Instead use [FFF Tool](https://github.com/yashaswee-exe/AndroidGuides/wiki/Flashing-firmware-using-FFF-Tool).


## Credits
> All credits goes to Jonas/docnok63/danielspringer.

## Notes
You can use these flasher script to 
* Switch region.
* Restore the system in case of a soft-brick/bootloop.
* Update an unlocked device. (Recently, Oppo has blocked local install on unlocked devices)
* Revert back to Stock ROM from a custom /international ROM.

## Getting started
* Download super flasher according to your device configuration: [Oneplus 13R](https://roms.danielspringer.at/index.php?dir=Oneplus+13R%2FSuper+Flashers) | [Ace5](https://roms.danielspringer.at/index.php?dir=Oneplus+Ace+5%2FSuper+Flashers)
* If you want to switch ColorOS to OxygenOS on Ace 5 download [this super flasher](https://roms.danielspringer.at/index.php?dir=Oneplus+Ace+5%2FOxygenOS%2FSuper+Flashers) instead.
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

> [!Important]
> If you are planning to lock the bootloader, make sure to local install the exact same version after booting into system. Then only run the following command:
```bash
fastboot flashing lock
```