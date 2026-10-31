## Fastboot OTA Flasher

A tool for flashing OTA zip packages (both **stock** and **custom ROMs**) via **fastboot**.

---

### ⚠️ Important: Anti-Rollback Protection (ARB)

> **Read this before flashing a stock ROM.**

Stock ROMs ship with **Anti-Rollback (ARB)** protection. Each OTA carries an ARB index, and your device will refuse (or brick on) packages with an index lower than what it has already burned in.

- ✅ **Only flash OTAs with `arb=1`.**
- ❌ Flashing an OTA with a different ARB value can **permanently brick your device**.
- Research how ARB works on your device and verify the OTA's ARB value *before* you flash.

Custom ROMs are also affected with this, do your due diligence before proceeding ahead.

---

### Download & Resources

| Resource | Link |
|---|---|
| 📄 Tool download | [Here](https://t.me/gt3neo5hub/521/490635) |
| 🎥 Video tutorial | [Here](https://t.me/gt3neo5hub/521/343021) |
| 🇮🇳 Hindi tutorial | [Here](https://youtu.be/SPYDUkDz078?si=Ynk2BYH5--Gt8Wan) |
| 📚 Another tutorial | [Here](https://youtu.be/A64FokEjBmo?si=8ebX7RUUFYqlUT2v) |

---

### Usage

![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20250217_021417_780.jpg)

1. Connect the phone in the fastboot mode:
``` bash
adb reboot bootloader
```

2. Verify that your device is recognized in fastboot by checking for its serial number.
``` bash
fastboot devices
```

3. Open the tool and navigate to the `Firmware Unpacker` section.

4. Select the custom ROM zip / full stock ROM ZIP file (not an incremental update) that you want to flash.

5. In the Mode section, select Full, and then click Press to Unpack to extract the firmware.

6. After unpacking, go to the `Firmware Flasher` section.

7. Click on Press to Flash and carefully follow the on-screen instructions during the flashing process.

8. You should see a `Flashing Complete` prompt.

9. If you are doing a dirty flash(updating ROM), click on the reboot button. If you are doing a clean flash, on your phone select English and format data.

10. Reboot and you are done.

---

## Disclaimer

Flashing firmware carries risk. This tool is provided **as is**, without warranty of any kind. You are solely responsible for any damage, data loss, or bricked devices. Back up your data and double-check ARB values before flashing.

---

## Credits

- Tool shared via the [gt3neo5hub](https://t.me/gt3neo5hub) Telegram community.
- Video tutorial credit: see the link above.