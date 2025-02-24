## Install the following modules:
* [Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext)
* [Zygisk Assistant](https://github.com/snake-4/Zygisk-Assistant) 
* [Play Integrity Fix](https://github.com/chiteroman/PlayIntegrityFix)

Your integrity should be fixed now.

> _If integrity is still failing, remove the above mentioned PIF module and install [this PIF module by osm0sis](https://github.com/osm0sis/PlayIntegrityFork/releases)._

***


## OPTIONAL BUT RECOMMENDED:
### HMAL - Some apps scan your installed app list for root managers & "suspicious" apps that uses root, you can setup Hide My App List:
1. Install [LsPosed](https://github.com/mywalkb/LSPosed_mod/releases/download/v1.9.3_mod/LSPosed-v1.9.3_mod-7244-zygisk-release.zip).
2. Install & enable [Hide My App List](https://github.com/pumPCin/HMAL) in LSPosed and setup a [blacklist template](https://github.com/mModule/guide_hma/blob/master/BlackList.md) including apps such as root manager, LSPosed modules, Shizuku etc that might get flagged by banking/payments app.
3. Go to HMAL > App manage > Select iMobile & other banking/payment app one by one > Enable Hide and select the template created in the previous step.
4. Clear data of the apps that are failing, reboot, and try to setup again.


### IAmNotADeveloper - If apps are giving you warnings/errors about developer options, USB debugging mode or wireless debugging mode.

- Install [LsPosed](https://github.com/mywalkb/LSPosed_mod/releases).
- Install [IAmNotADeveloper](https://github.com/Xposed-Modules-Repo/xyz.xfqlittlefan.notdeveloper) Lsposed module.
- Go to LsPosed > IAmNotADeveloper  > Select the apps that are giving you such warnings.
- Force stop the target apps and viola.

### ProtectaAi - To fix root detection on KotakNEO, iPartner Pro, ICICI iMobile App follow [this guide.](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-KotakNEO,-iPartner-Pro,-ICICI-iMobile-App-on-Rooted-Phone:)


***

Above mentioned steps are enough to make most apps work after rooting, just in case if some apps are still failing, try this:
### Tricky Store - Adding apps in target.txt
- Install [Tricky Store](https://github.com/5ec1cff/TrickyStore)
- Use a root file browser (like MT or Solid File Manager), navigate to 
/data/adb/tricky_store/target.txt
- Edit target.txt file and paste package names of the app that usually detects root, followed by an exclamation mark (❗️)
- For example, I added the following in the target.txt file.
`com.sbi.lotusintouch!`
`com.csam.icici.bank.imobile!`
`com.microsoft.teams!`
- Save the file, force stop the app you are trying to fix, reboot & try again.
