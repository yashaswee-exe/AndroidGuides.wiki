## NOTE:
* This guide is specifically for above mentioned 3 apps, won't work for other banking apps until & unless the Protecttai-Bypass module is updated and support is added for more apps.
* For the rest of the apps, [this guide](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-integrity-and-fix-root-detection) is enough.


***


1. Follow all the steps in [this guide](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-integrity-and-fix-root-detection). And sure iMobile is added in IAmNotADeveloper.
2. [Setup LsPosed](https://github.com/mywalkb/LSPosed_mod/releases/download/v1.9.3_mod/LSPosed-v1.9.3_mod-7244-zygisk-release.zip)
3. Enable [Protecttai-Bypass](https://github.com/sidex15/Protecttai-Bypass/releases) in LSPosed and tick imobile.
4. Enable Hide My App List in LSPosed and setup a blacklist template including apps such as root manager, LSPosed modules, Shizuku etc that might get flagged by banking/payments app.
5. Go to HMAL > App manage > Select iMobile. Enable Hide and select the template created in the previous step.
6. Clear data of the iMobile app, reboot and try to setup again.
7. If still not working clear data of the iMobile app and try to setup after sometime.