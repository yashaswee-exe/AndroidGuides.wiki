
***
## Fixing Integrity 
### Installing required modules:
* [ReZygisk](https://github.com/PerformanC/ReZygisk/releases) (If using KernelSU, Magisk has Zygisk by default)
* [Play Integrity Fix](https://github.com/chiteroman/PlayIntegrityFix)
* [Tricky Store](https://github.com/5ec1cff/TrickyStore) 

### Configure PlayIntegrityFix
* Open Modules tab in KernelSU/Magisk manager.
* On the PIF module, tap `Fetch pif.json` to retrieve the config file.

### Configure TrickyStore
* Open Modules tab in KernelSU/Magisk manager.
* Find tricky store in the modules list.
* Flash [this ](https://github.com/KOWX712/Tricky-Addon-Update-Target-List) module, if you don't see an action/open button on Tricky Store.
* Tap the Action/Open button.
* Tap the menu and select:
   - Select All
   - Deselect Unnecessary
   - Set Valid Keybox

### Set Security Patch Date
* Tap the above menu again.
* Select Set Security Patch.
* Tap Get Security Patch Date.
* Then tap Save.

>If you are using any custom ROMs, make sure to disable any integrity fix spoof that comes with the ROM (if any).

Your integrity should be fixed now. You can check integrity using [this app](https://play.google.com/store/apps/details?id=gr.nikolasspyr.integritycheck). You should see atleast 2 ticks in the legacy tab.


## Hiding root detection:
### Magisk Users
* Go to Magisk settings.
* Enable Denylist.
* Add affected apps to the Denylist.
> You MUST select the following in Denylist: `Google Play Store`, `Google Services Framework` and `Google Play Services`.

### KernelSU Users
* Go to KernelSU settings and disable `Unmount modules by default`
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20250228_120822_753.jpg)

* In KernelSU now search for all the apps that detects root. Click on `Custom` and then enable `Unmount module`.
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20250228_120822_649.jpg)

* `Skip this if using ReZygisk, but if using Zygisk Next` Go to Zygisk Next and enable `Enfore Denylist`
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20250228_120822_404.jpg)

## IF APPS ARE STILL DETECTING ROOT/CRASHING
### HideMyAppList 
> Some apps scan your installed app list for root managers & "suspicious" apps that uses root, you can setup Hide My App List:

> If using Magisk, you can skip this step and instead from Magisk settings use `Hide the Magisk App` option, choose any unrelated name.

> If you are using OxygenOS/ColorOS/RealmeUI, add KernelSU Manager in "Hide Apps" and this should hide it from all other apps.

Rest of you, follow the following steps:
1. Install [LsPosed](https://github.com/mywalkb/LSPosed_mod/releases/download/v1.9.3_mod/LSPosed-v1.9.3_mod-7244-zygisk-release.zip).
2. Install & enable [Hide My App List](https://github.com/pumPCin/HMAL) in LSPosed and setup a [blacklist template](https://github.com/mModule/guide_hma/blob/master/BlackList.md) including apps such as root manager, LSPosed modules, Shizuku etc that might get flagged by banking/payments app.
3. Go to HMAL > App manage > Select iMobile & other banking/payment app one by one > Enable Hide and select the template created in the previous step.
4. Clear data of the apps that are failing, reboot, and try to setup again.


***


### Spoofing unlocked bootloader status
> Some apps also looks for unlocked bootloader status, adding apps in target.txt helps with this.
> Helps with WhatsApp, Axis Bank etc.
- Install [Tricky Store](https://github.com/5ec1cff/TrickyStore)
- Use a root file browser (like MT or Solid File Manager) and give it root access.
- Navigate to 
/data/adb/tricky_store/target.txt
- Edit target.txt file and paste [package names](https://play.google.com/store/apps/details?id=com.csdroid.pkg) of the app that usually detects root, _followed by an exclamation mark (❗️)_
- For example, I added the following in the target.txt file.
``` bash
com.sbi.lotusintouch!
com.csam.icici.bank.imobile!
com.microsoft.teams!
com.axis.mobile!
com.whatsapp!
```
- Save the file, clear data of the app you are trying to fix, reboot & try again.

***

### If you are unable to setup WhatsApp, follow [this guide](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-WhatsApp-after-root-or-unlocking-bootloader).
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/12bedfb5eb2427fff7bf5.jpg)

***

### ProtectaAi
> To fix root detection on KotakNEO, iPartner Pro, ICICI iMobile App follow [this guide.](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-KotakNEO,-iPartner-Pro,-ICICI-iMobile-App-on-Rooted-Phone:)

***

### IAmNotADeveloper
> If apps are giving you warnings/errors about developer options, USB debugging mode or wireless debugging mode.

> NOTE: Only use this if you are seeing above mentioned warning/error or else skip it.

- Install [LsPosed](https://github.com/mywalkb/LSPosed_mod/releases).
- Install [IAmNotADeveloper](https://github.com/Xposed-Modules-Repo/xyz.xfqlittlefan.notdeveloper) Lsposed module.
- Go to LsPosed > IAmNotADeveloper  > Select the apps that are giving you such warnings.
- Force stop the target apps and viola.

***
