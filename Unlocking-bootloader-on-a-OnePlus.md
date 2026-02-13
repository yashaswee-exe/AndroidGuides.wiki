This repository contains the installation procedures for LineageOS on the **OnePlus 13R (giulia)**, based on the official LineageOS Wiki.

> **⚠️ Warning:** Unlocking the bootloader and installing a custom ROM will void your warranty and wipe all user data. Proceed with caution.

---

## 📋 Prerequisites

1. **Tools:** Ensure `adb` and `fastboot` are installed and added to your system path.
42  **Drivers:** Windows users should ensure the device is recognized in Device Manager without errors.

---

## Unlocking the Bootloader

1.  Enable **Developer Options** (Settings > About Phone > Tap 'Build Number' 7 times).
2.  Enable **OEM Unlocking** and **USB Debugging** in Developer Options.
3.  Connect the device to your PC and run:
    ```bash
    adb -d reboot bootloader
    ```
4.  Once in fastboot mode, verify connection:
    ```bash
    fastboot devices
    ```
5.  Unlock the bootloader:
    ```bash
    fastboot flashing unlock
    ```
6.  Follow the on-screen prompts on the device to confirm the unlock. The device will factory reset and reboot.
7.  **Re-enable USB Debugging** once the device reboots into the stock OS.

---

## 🎉 Step 6: Reboot

1.  Go back to the main menu.
2.  Select **Reboot system now**.
3.  The first boot may take up to 15 minutes. Enjoy!

---

**Resources:**
* [Official LineageOS Wiki - giulia](https://wiki.lineageos.org/devices/giulia/)
* [LineageOS Downloads](https://download.lineageos.org/devices/giulia/)
