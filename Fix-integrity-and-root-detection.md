
***
## FIXING INTEGRITY
### Installing required modules:
* [ReZygisk](https://github.com/PerformanC/ReZygisk/releases)
* [Tricky Store](https://github.com/5ec1cff/TrickyStore)
* [Tricky Store Add-on](https://github.com/KOWX712/Tricky-Addon-Update-Target-List)
* [Play Integrity Fix Fork](https://github.com/EricInacio01/PlayIntegrityFix-NEXT/releases)

### Configuring PlayIntegrityFix
* Open Modules tab in KernelSU/Magisk manager.
* On the PIF module, tap Fetch pif.json to retrieve the config file.

> Check integrity now, if you already have atleast 2 green ticks aka device integrity, you can skip the below "Configuring TrickyStore" steps.

### Configuring TrickyStore:
> If your integrity is not fixed using above mentioned PIF Module follow this.
* Open Modules tab in KernelSU/Magisk manager.
* Find Tricky Store in the modules list.
* Tap on Open/Action button.
* Click on menu
``` bash
1. Select All > Save
2. Deselect Unecessary > Save
3. Set Valid Keybox
4. Set Security Patch > get security patch date.
```
* Done ✅

>If you are using any custom ROMs, make sure to disable any integrity fix spoof that comes with the ROM (if any).

Your integrity should be fixed now. You can check integrity using [this app](https://play.google.com/store/apps/details?id=gr.nikolasspyr.integritycheck).

## HIDING ROOT DETECTIONS
### Magisk
* Go to Magisk settings.
* Enable Denylist.
* Add affected apps to the Denylist.
> You MUST select the following in Denylist: `Google Play Store`, `Google Services Framework` and `Google Play Services`.

### KernelSU
*  Install [ReZygisk](https://github.com/PerformanC/ReZygisk/releases).
* Go to KernelSU settings and disable `Unmount modules by default`
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20250228_120822_753.jpg)

* In KernelSU now search for all the apps that detects root. Click on `Custom` and then enable `Unmount module`.
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20250228_120822_649.jpg)

* `Skip this if using ReZygisk, but if using Zygisk Next` Go to Zygisk Next and enable `Enfore Denylist`
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20250228_120822_404.jpg)

## IF APPS ARE STILL DETECTING ROOT/CRASHING
### Hide your root manager & other root related apps 
Some apps scan your installed app list for root managers & "suspicious" apps that uses root, you can setup Hide My App List:

> If using Magisk, you can skip this step and instead from Magisk settings use `Hide the Magisk App` option, choose any unrelated name.

> If you are using OxygenOS/ColorOS/RealmeUI or latest version of NothingOS, add KernelSU Manager/other root related apps into "Hide Apps" (search in phone settings) and doing this should hide it from all other apps.

Rest of you, follow the following steps to setup HideMyAppList LsPosed Module:
1. Install [LsPosed](https://github.com/JingMatrix/LSPosed/releases).
2. Install & enable [Hide My App List](https://github.com/pumPCin/HMAL) in LSPosed and setup a [blacklist template](https://github.com/mModule/guide_hma/blob/master/BlackList.md) including apps such as root manager, LSPosed modules, Shizuku etc that might get flagged by banking/payments app.
3. Go to HMAL > App manage > Select iMobile & other banking/payment app one by one > Enable Hide and select the template created in the previous step.
4. Clear data of the apps that are failing, reboot, and try to setup again.

***

### Spoofing unlocked bootloader status
Some apps also looks for unlocked bootloader status, adding apps in target.txt helps with this.
> Helps with WhatsApp, Axis Bank etc.
- Open tricky store add-on. 
(If you don't know what this means check `Configure Tricky Store` steps above.)
- Find the target app (let's say WhatsApp).
- Make sure it's ticked, now long press on the app name and select the green exclamation mark.
- Hit save.

***

### Changing device id
> Many apps ban the device id as soon as root/modifications are detected
So, even after doing all the steps described above the app is not working you can try changing the device id.
Use this module: https://github.com/sidex15/deviceidchanger

***

### IAmNotADeveloper Lsposed Module
> If apps are giving you warnings/errors about developer options, USB debugging mode or wireless debugging mode.
> NOTE: Only use this if you are absolutely not able to access the app with developer options enabled or else skip it.

- Install [LsPosed](https://github.com/JingMatrix/LSPosed/releases).
- Install [IAmNotADeveloper](https://github.com/Xposed-Modules-Repo/xyz.xfqlittlefan.notdeveloper) Lsposed module.
- Go to LsPosed > IAmNotADeveloper  > Select the apps that are giving you such warnings.
- Force stop the target apps and viola.

***

### [Outdated] ProtectaAi 
> To fix root detection on KotakNEO, iPartner Pro, ICICI iMobile App follow [this guide.](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-KotakNEO,-iPartner-Pro,-ICICI-iMobile-App-on-Rooted-Phone:)

***

### If you are unable to setup WhatsApp, follow [this guide](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-WhatsApp-after-root-or-unlocking-bootloader).
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/12bedfb5eb2427fff7bf5.jpg)

***
