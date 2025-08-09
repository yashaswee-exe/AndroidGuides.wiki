## Credits
> All credits goes to Jonas/docnok63/danielspringer.

## Notes
* You can use the super flasher to restore the system in case of a bootloop or a corrupt system.
* You can also use this to revert back to Stock ROM from a custom ROM.

## Getting started
* Download super flasher: [Oneplus 13R](https://roms.danielspringer.at/index.php?dir=Oneplus+13R%2FSuper+Flashers) | [Ace5](https://roms.danielspringer.at/index.php?dir=Oneplus+Ace+5%2FSuper+Flashers)
* If your device is not getting detected, update drivers.

## Lets start
> Extract the zip file from the super flasher zip. 

> Reboot your phone into Fastboot mode:
```bash
fastboot reboot bootloader
```
> Run the bat file Super_Flasher13R.bat

Something like this
![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/Screenshot_20250809-153608-display-18.png)

> When Prompted select "English" as the language on phone, do not press any button after that.

![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/Screenshot_20250809-154127-display-18.png)

> Press enter on the terminal screen to continue flashing and wait for the flasher to finish installation.

> Select format when prompted to format the device

![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/Screenshot_20250809-154643-display-18.png)

> Reboot the device.

> Lock bootloader if required.
```bash
fastboot flashing lock
```