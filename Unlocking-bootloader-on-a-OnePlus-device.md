## Unlocking the bootloader 
> [!Caution]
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

#### 📋 Prerequisites

> [!Important]
> Doing below step is very important since this will flash same firmware on both slots, which is very important before you lock the bootloader, `or else it might brick`.

Flash stock firmware (even if you are already on stock firmware) using [this guide](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fastboot-Flasher-for-OnePlus-devices). 
If the above tool, doesn't support your device use [FFF Tool](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fixing-bootloader-on-ColorOS17).

#### Boot into fastboot and execute:

> [!Warning]
> Executing this command will wipe your data.
```
fastboot flashing lock
```

---