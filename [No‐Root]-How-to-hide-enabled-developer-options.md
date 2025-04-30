> Helps with apps like Digilocker, iMobile, Axis Bank app.

***
### Let's start
* Download & install [Geto app](https://github.com/JackEblan/Geto/releases/).
* Give the following permission using adb:
``` bash
adb shell pm grant com.android.geto android.permission.WRITE_SECURE_SETTINGS
```
> If you don't have a PC, you can also give the above permission using Shizuku and [ashell](https://github.com/yashaswee-exe/AndroidGuides/blob/main/aShell.You.v3.7.0.apk) app. Google/YT how to use.
>But then the command will be
``` bash
pm grant com.android.geto android.permission.WRITE_SECURE_SETTINGS
```

* Go to Geto app, search & tap the app that is giving warning/error regarding enabled developer options.

* Tap the 2nd "gear" icon on the bottom and add the entries as mentioned in the below screenshot:
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/IMG_20250416_022700.jpg)

* Hit "Add".

* Force stop the target app and done!

***

> If you have root, you can use IAmNotADeveloper LsPosed Module instead. [Here is the guide for it.](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-integrity-and-root-detection#iamnotadeveloper---if-apps-are-giving-you-warningserrors-about-developer-options-usb-debugging-mode-or-wireless-debugging-mode)