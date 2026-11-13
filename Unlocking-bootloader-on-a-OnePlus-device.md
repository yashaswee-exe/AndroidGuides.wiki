# Unlocking & Locking the Bootloader on OnePlus Devices

> ⚠️ **Warning**
> - Unlocking the bootloader **erases all data** on the phone. Back up everything first.
> - It may affect your warranty, Play Integrity results, and some banking or DRM-dependent apps.
> - You do this at your own risk. I am not responsible for bricked devices.

---

## Requirements

- A OnePlus phone with enough charge (**at least 60%**)
- A USB cable, preferably the original one
- A Windows, Linux or macOS PC
- [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) (contains `adb` and `fastboot`)
- On Windows: a working USB driver (Google USB driver or the OnePlus/Qualcomm driver)

> **Carrier-locked variants:** Some carrier models (for example certain T-Mobile/Metro OnePlus phones) can't be unlocked with the steps below. The carrier has to approve it first.

---

## Part 1: Unlock the bootloader

### 1. Enable Developer options

1. Go to **Settings → About device → Version**
2. Tap **Build number** 7 times
3. Enter your PIN if asked

### 2. Enable OEM unlocking and USB debugging

1. Go to **Settings → System → Developer options**
2. Turn on **OEM unlocking**
3. Turn on **USB debugging**

> If **OEM unlocking** is greyed out, connect to Wi-Fi, make sure no work or school account or device-management policy is active, restart, and check again. On some devices it can take a short while to become available.

### 3. Check that the PC sees the phone

Open a terminal in your platform-tools folder:

```bash
adb devices
```

Accept the **Allow USB debugging** prompt on the phone. Your device should be listed as `device`.

### 4. Reboot into bootloader mode

```bash
adb reboot bootloader
```

Check the connection:

```bash
fastboot devices
```

### 5. Unlock

```bash
fastboot flashing unlock
```

On the phone, use the **volume keys** to select **Unlock the bootloader** and confirm with the **power button**.

> **Older OnePlus models** (such as the OnePlus 6T and earlier) use this command instead:
> ```bash
> fastboot oem unlock
> ```

The phone wipes itself and reboots. The first boot can take several minutes.

### 6. Verify

```bash
adb reboot bootloader
fastboot getvar unlocked
```

The result should say `unlocked: yes`.

---

## Part 2: Re-lock the bootloader

> 🛑 **Read this first**
> Only re-lock if the phone is running **100% stock, unmodified firmware** (stock boot, vendor_boot, recovery, vbmeta and so on).
> Re-locking with a custom ROM, custom recovery, modified boot image or root can leave the phone **bricked or stuck in a boot loop**.
> Re-locking also **wipes all data** again.

### 1. Return to stock

1. Flash the full official firmware for your exact model and region (via fastboot ROM, a full OTA package, or the manufacturer's flashing tool).
2. Remove root and custom recovery. Boot into the system and confirm it starts normally.

### 2. Reboot into bootloader

```bash
adb reboot bootloader
```

### 3. Lock

```bash
fastboot flashing lock
```

Confirm on the phone with the **volume keys** and **power button**.

> **Older models:**
> ```bash
> fastboot oem lock
> ```

The phone wipes and reboots into setup.

### 4. Verify

```bash
adb reboot bootloader
fastboot getvar unlocked
```

The result should say `unlocked: no`.

### 5. Optional: turn OEM unlocking off again

Go to **Settings → System → Developer options → OEM unlocking** and turn it off.

---

## Troubleshooting

| Problem | What to try |
|---|---|
| `fastboot devices` shows nothing | Install or update the USB driver, try another cable or USB port, and use a USB 2.0 port if available |
| `adb devices` shows `unauthorized` | Revoke USB debugging authorizations in Developer options, then reconnect and accept the prompt |
| `waiting for any device` | Phone isn't in fastboot mode, or the driver is missing |
| `FAILED (remote: 'Flashing Unlock is not allowed')` | OEM unlocking is off, greyed out, or blocked by the carrier |
| Boot loop after locking | You locked with non-stock firmware. Unlock again and flash the full stock ROM, or use EDL/unbrick tools |

---

*Last updated: YYYY-MM-DD*