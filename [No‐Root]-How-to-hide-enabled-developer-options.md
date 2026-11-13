> Helps with apps like Digilocker, iMobile, Axis Bank app.

***
### Let's start
* Download & install [Geto app](https://github.com/JackEblan/Geto/releases/).
* Give the following permission using adb:
``` bash
adb shell pm grant com.android.geto android.permission.WRITE_SECURE_SETTINGS
```
> If you don't have a PC, you can also give the above permission using Shizuku and [ashell](https://f-droid.org/en/packages/in.sunilpaulmathew.ashell/) app. Google/YT how to use.
>But then the command will be
``` bash
pm grant com.android.geto android.permission.WRITE_SECURE_SETTINGS
```

* Go to Geto app, search & tap the app that is giving warning/error regarding enabled developer options.

* Tap this "gear" icon on the bottom and click on all the + icons.
![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/screenshots/IMG_20260117_190739_235.jpg)

* To hide Wireless Debugging enabled, add the following configuration:


-------
- Scope / Settings Type: Global
- Settings Label: Hide Wireless USB Debugging
- Setting Key: adb_wifi_enabled
- Settings Value on Launch: 0 (turns wireless debugging off while using the app)
- Settings Value on Revert: 1 (restores wireless debugging when you exit the app)
--------

* Now press the "Android like icon" on the bottom-right, it'll launch the target application as usual without any errors.
* Cheers!
***

> If you have root, you can use IAmNotADeveloper LsPosed Module instead. [Here is the guide for it.](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-integrity-and-root-detection#iamnotadeveloper---if-apps-are-giving-you-warningserrors-about-developer-options-usb-debugging-mode-or-wireless-debugging-mode)

***