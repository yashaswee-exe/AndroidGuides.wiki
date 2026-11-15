## Fastboot Firmware Flasher
![Firmware](https://img.shields.io/badge/Firmware-OxygenOS/ColorOS-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-Yellow)
![Requirement](https://img.shields.io/badge/Requirement-Unlocked%20Bootloader-red)

A tool for flashing OTA zip packages (both **stock** and **custom ROMs**) via **fastboot**.

> [!Note]
> This tool only for Windows.
Linux/mac users can try [this tool](https://github.com/mrFrok/LibreFastbootFirmwareFlasher), steps should be fairly similar.

---

### Disclaimer

> [!Caution]
> Bootloader must be unlocked.
> This tool is an UNOFFICIAL method and carries risk. You are solely responsible for any damage, data loss, or bricked devices. Back up your data and double-check ARB values before flashing.

---

### Important: Anti-Rollback Protection (ARB)

> [!Important]
> Stock ROMs ship with **Anti-Rollback (ARB)** protection. Each OTA carries an ARB index, and your device will brick with packages with an index lower than what it has already burned in.

- `arb=1`: You can ONLY flash other arb=1 firmwares.
- `arb=0`: If the status of your latest firmware is arb=0, you are free to flash any firmware you choose.

[Find arb status for your device here](https://bartixxx32.github.io/OnePlus-antirollchecker/)

> [!Note]
> Custom ROMs are also affected with this, do your due diligence before proceeding ahead.

---

### Download & Resources

| Resource | Link |
|---|---|
| 📄 Tool download | [Here](https://t.me/fastbootfirmwareflasher/25) |
| ⚙️ OTA zip | [Here](https://roms.danielspringer.at/ota.php) |
| 🎥 Video tutorial | [Here](https://t.me/gt3neo5hub/521/343021) |
| 🇮🇳 Hindi tutorial | [Here](https://youtu.be/SPYDUkDz078?si=Ynk2BYH5--Gt8Wan) |
| 📚 Another tutorial | [Here](https://youtu.be/A64FokEjBmo?si=8ebX7RUUFYqlUT2v) |

---

### Usage

![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20250217_021417_780.jpg)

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

### Troubleshooting

| Problem | What to try |
|---|---|
| `fastboot devices` shows nothing | Install or update the USB driver, try another cable or USB port, and use a USB 2.0 port if available |
| `adb devices` shows `unauthorized` | Revoke USB debugging authorizations in Developer options, then reconnect and accept the prompt |
| `waiting for any device` | Phone isn't in fastboot mode, or the driver is missing |
| `FAILED (remote: 'Flashing Unlock is not allowed')` | OEM unlocking is off, greyed out, or blocked by the carrier |

---

### Credits
Tool shared via the [gt3neo5hub](https://t.me/gt3neo5hub) Telegram community.

---