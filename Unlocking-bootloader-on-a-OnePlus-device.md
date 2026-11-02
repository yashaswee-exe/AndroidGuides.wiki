## Unlocking the bootloader 
> [!Warning]
> Unlocking/locking the bootloader will wipe all user data. Proceed with caution and make backup of all important files.

---

### 📋 Prerequisites

- **Tools:** Download latest [platform-tools](https://developer.android.com/tools/releases/platform-tools).
- **Drivers:** Windows users should ensure the device is recognized in Device Manager without errors.

> [!Tip]
> Make sure to remove PIN/password and logout of all google accounts.

---

### 🏁 Let's start

1.  Enable **Developer Options** (Settings > About Phone > Tap 'Build Number' 7 times).
2.  Enable **OEM Unlocking** and **USB Debugging** in Developer Options.
3.  Download and extract platform tools from above. Open cmd window in the extracted platform tools folder.
4. Connect the device to your PC and run:
    ```bash
    adb reboot bootloader
    ```
5.  Once in fastboot mode, verify connection:
    ```bash
    fastboot devices
    ```
6.  Unlock the bootloader:
    ```bash
    fastboot flashing unlock
    ```
7.  Follow the on-screen prompts on the device to confirm the unlock. The device will factory reset and reboot.

---

## Locking the bootloader 

| Resource | Download Link |
|---|---|
| 📄 FFF Tool | [Here](https://t.me/gt3neo5hub/492871) |
| ⚙️ OTA zip | [Here](https://roms.danielspringer.at/ota.php) |

### 📋 Prerequisites
1. (a) Make sure you are completely stock, partition like boot, init_boot, recovery etc should be unmodified. <br/>
(b) If you are not sure what partitions are modified, just flash the complete firmware using [FFF tool with OTA zip](https://github.com/yashaswee-exe/AndroidGuides/wiki/Flashing-firmware-using-FFF-Tool) <br/>

2. You should have the same firmware on both slots. To make this happen, local install your current firmware once again. <br/>

#### Steps
Once you are absolutely sure about the above 2 points, then boot into fastboot and execute:

> [!Warning]
> Executing this command will wipe your data.
```
fastboot flashing lock
```

---