### Credits 🫡
> All credits go to Jonas.
--- 
### You can use these flashers to 
* Switch region.
* Restore the system in case of a soft-brick/bootloop.
* Update an unlocked device. (Recently, Oppo has blocked local install on unlocked devices)
* Revert back to Stock ROM from a custom /different region firmware.
---
> [!Note]
> If your [PC/laptop CPU architecture is not supported](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20261126_174609_388.jpg) for the builder tool to run or you have a mac 🙂 or just if you want to build the flasher using your phone itself, you can checkout the `flasher` tab in this Android application: <br/>
https://github.com/WajahatNaeem056/OnePlus_Updater
---
### Building the Flasher
If you already have a flasher, skip this step and [jump to this step](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fastboot-Flasher-for-OnePlus-devices#executing-the-flasher). <br/>
If you don't, download the [Flasher Builder Tool from here](https://github.com/koaaN/Flasher_Builder/releases).
![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/image.png)

#### Step 1: Select the `device`, `region` and `flasher type` you are generating
> [!Caution]
> Read this carefully.

1. Device 
- You need to select the device you have.     
  - If you have a CN device but running/converting to international, still you need to select the CN device here.
  - Example, if you have an Ace5, running OxygenOS IN/GLO, you still need to select Ace5 (CN device).

2. Flasher Type: 
- CN device:
  - It will be always `Super Flasher`.

- IN/GLO/EU/NA device:
  - If you are switching region, you need to select `Super Flasher`.
  - If you are already on your device's stock region, you have to select `Regional Flasher`.

3. Region
- Select your target region.
  - If you are converting, select whatever region you want to convert to.
  - If you are updating, just select whatever region you are already on.

#### Step 2: Downloading bloats
* The tool will automatically decide & download what all bloats are required based on device's configuration you selected in Step 1 _(so select it correctly)_.
* Click on `Download bloat`.
* Wait for the download to complete. ⌛ 
* Once completed, you should see `Already downloaded`.

#### Step 3: Provide OTA.zip of the firmware version you want to install
> [!Important]
> If you have a CN Ace 5 and you want to convert to 13R IN, you need the 13R IN firmware link.
* Go to https://roms.danielspringer.at/ota.php
* Select `Device`, `Region` & `Version` correctly > Open Firmware > Copy OTA link.
* Come back to Flasher Builder tool > 03 > Select `Download URL` tab > Paste the OTA link you just copied.
* Hit `Build package`.
* Wait for the build to complete. ⌛
* Once `package complete` > `Open Output folder`.
![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/Screenshot%202026-11-11%20221812.jpg)

> [!Note]
> If you are getting errors while building, try downloading the OTA first and then select the .zip instead of providing the ota URL in 03.

---
### Executing the Flasher
> [!Important]
> Once the flashing has started, pay attention, it will instruct you the things you need to do during the flashing process on the phone. Follow the instructions as it is, do not do anything extra/ahead.

> [!Note]
> If it is saying "waiting for device", you need to update drivers. [Here is a quick guide.](https://t.me/fix_fastboot_drivers/23) and the flashing process will resume on its own, you don't have to restart the process.

1. Extract the flasher zip. 

2. Reboot your phone into Fastboot mode:
```bash
adb reboot bootloader
```
3. Run the `.bat` file, if you are on Windows or `.sh` if you are on Linux.

![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20250809_155832_881.jpg)

4. When prompted, select "English" as the language on the phone, do not press any button after that.

![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/Screenshot_20250809-154127-display-18.png)

5. Hit `Enter` on the terminal screen to continue flashing and wait for the flasher to finish installation.

6. Select "Format" on the device, if prompted to format the device.

![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/Screenshot_20250809-154643-display-18.png)

7. Wait for the flasher to do its job. ⌛ Follow on-screen instructions and your phone should reboot on its own, once completed.

> [!Note]
> If you are seeing `FAILED` in the logs, DO NOT reboot, try flashing once again.

---
### Locking the bootloader
> [!Caution]
> If you are planning to lock the bootloader, and you have a CN device, locking bootloader with international firmware will break the OTA/ other drawbacks, check in device specific groups first. [Telegram Communities](https://t.me/oneplusarchive)

```bash
fastboot flashing lock
```

---

### Troubleshooting

| Problem | What to try |
|---|---|
| `fastboot devices` shows nothing | Install or update the USB driver, try another cable or USB port, and use a USB 2.0 port if available |
| `adb devices` shows `unauthorized` | Revoke USB debugging authorizations in Developer options, then reconnect and accept the prompt |
| `waiting for any device` | Phone isn't in fastboot mode, or the driver is missing |
| `FAILED (remote: 'Flashing Unlock is not allowed')` | OEM unlocking is off, greyed out, or blocked by the carrier |

---
