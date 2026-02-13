
This guide provides instructions for unlocking the bootloader on a OnePlus device

> **Warning:** Following these instructions will wipe all data on your device. Proceed at your own risk.

## 📋 Prerequisites

1. **Tools:** Install `adb` and `fastboot` on your PC.
2. **Driver Check:** Ensure your PC recognizes the device in both ADB and Fastboot modes.
3. **Battery:** Charge your device to at least 50%.

---

## 🔓 Step 1: Unlocking the Bootloader

1. Enable **Developer Options** on your phone (Settings > About Phone > Tap 'Build Number' 7 times).
2. Enable **OEM Unlocking** and **USB Debugging** in Developer Options.
3. Connect the phone to your PC.
4. Open a terminal/command prompt and reboot to bootloader:
   ```bash
   adb -d reboot bootloader
