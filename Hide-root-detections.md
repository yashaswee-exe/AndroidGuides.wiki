> [!Note]
> Follow [this guide ](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-integrity-and-root-detection) to fix integrity first (if not already fixed).

> Having susfs beforehand would be helpful but regardless you can follow this guide, it should be enough for most apps.

## 1. Add apps to Denylist:
### Magisk
* Go to Magisk settings.
* Enable Denylist.
* Add affected apps to the Denylist.

> [!IMPORTANT]
> You MUST select the following in Denylist: `Google Play Store`, `Google Services Framework` and `Google Play Services`.

### KernelSU
*  Install [ReZygisk](https://github.com/PerformanC/ReZygisk/releases).
* Go to KernelSU settings and disable `Unmount modules by default`
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20250228_120822_753.jpg)

* In KernelSU now search for all the apps that detect root. Click on `Custom` and then enable `Unmount module`.
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20250228_120822_649.jpg)

> [!Note]
> `Skip this if using ReZygisk, but if using Zygisk Next` Go to Zygisk Next and enable `Enfore Denylist` 

![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20250228_120822_404.jpg)

***

## 2. Hide your root manager & other root related apps:
Some apps scan your installed app list for root managers & "suspicious" apps that uses root, you can setup Hide My App List:

> [!Note]
> If using Magisk, you can skip this step and instead, from Magisk settings, use `Hide the Magisk App` option, choose any unrelated name.

> [!Note]
> If you are using OxygenOS/ColorOS/RealmeUI or the latest version of NothingOS, add KernelSU Manager/other root related apps into "Hide Apps" (search in phone settings), and doing this should hide it from all other apps.

Rest of you, follow the following steps to setup HideMyAppList LsPosed Module:
1. Install [LsPosed](https://github.com/JingMatrix/LSPosed/releases).
2. Install & enable [Hide My App List](https://github.com/pumPCin/HMAL) in LSPosed and setup a [blacklist template](https://github.com/mModule/guide_hma/blob/master/BlackList.md) including apps such as root manager, LSPosed modules, Shizuku etc that might get flagged by banking/payments apps.
3. Go to HMAL > App manage > Select iMobile & other banking/payment apps one by one > Enable Hide and select the template created in the previous step.
4. Clear the data of the apps that are failing, reboot, and try to setup again.

***

## 3. Spoofing unlocked bootloader status:
Some apps also look for unlocked bootloader status; adding apps in target.txt helps with this.
> Helps with WhatsApp, Axis Bank, etc.
- Install and open [tricky store add-on](https://github.com/KOWX712/Tricky-Addon-Update-Target-List/releases). 
- Find the target app (let's say WhatsApp).
- Make sure it's ticked, now long-press on the app name and select the green exclamation mark.
- Hit save.

***

## 4. IAmNotADeveloper Lsposed Module
If apps are giving you warnings/errors about developer options, USB debugging mode, or wireless debugging mode.
> [!Important]
> Only use this if you are absolutely not able to access the app with developer options enabled, or else skip it.

- Install [LsPosed](https://github.com/JingMatrix/LSPosed/releases).
- Install [IAmNotADeveloper](https://github.com/Xposed-Modules-Repo/xyz.xfqlittlefan.notdeveloper) Lsposed module.
- Go to LsPosed > IAmNotADeveloper  > Select the apps that are giving you such warnings.
- Force stop the target apps and voila.

***

## 5. Changing device ID:
> Many apps ban the device ID as soon as root/modifications are detected
So, even after doing all the steps described above, the app is not working. You can try changing the device ID.
Use this module: https://github.com/sidex15/deviceidchanger

***

## 6. Other app specific detections:
### WhatsApp 
If you are unable to setup WhatsApp, follow [this guide](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-WhatsApp-after-root-or-unlocking-bootloader).
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/12bedfb5eb2427fff7bf5.jpg)

### Rail One / IRCTC
Make sure you have done all the above steps and then add `*.appsec.cris.org.in` to your dns filter/denylist/blocklist.

Reference: Using NextDNS here
![alt](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/Screenshot_2026-11-05-21-59-22-51_3aea4af51f236e4932235fdada7d1643.jpg)

### KotakNEO, iPartner Pro, ICICI iMobile App
Follow [this guide.](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-KotakNEO,-iPartner-Pro,-ICICI-iMobile-App-on-Rooted-Phone:).
> Might be outdated now, but you can try.

***
