## This might not work anymore, we have run out of older whatsapp versions that doesn't have such stupid detections. But, try once.

![](https://github.com/yashaswee-exe/AndroidGuides/blob/main/12bedfb5eb2427fff7bf5.jpg)
> You can fix this WhatsApp issue using other modules like WA Enhancer etc, but I personally don't recommend using mods on WhatsApp since they are very strict about it.

## Prerequisites:
- Root.
- Atleast device Integrity. If not, follow [this guide](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-integrity-and-root-detection).
- Uninstall KernelSU manager for this process OR [HMAL](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-integrity-and-root-detection#hmal---some-apps-scan-your-installed-app-list-for-root-managers--suspicious-apps-that-uses-root-you-can-setup-hide-my-app-list) to hide KernelSU Manager. If using Magisk, change Magisk Manager package name from Magisk settings.

***

## Instructions to fix WhatsApp by spoofing the bootloader unlocked status:
1. Install [Tricky Store ](https://github.com/5ec1cff/TrickyStore) module.
2. Navigate to `/data/adb/tricky_store/target.txt` using root file explorer like (Solid or MT File Manager).
3. Add the following in target.txt
``` bash
com.whatsapp!
com.whatsapp.w4b!
```
4. Uninstall KernelSU manager or setup [HAML](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-integrity-and-root-detection#hmal---some-apps-scan-your-installed-app-list-for-root-managers--suspicious-apps-that-uses-root-you-can-setup-hide-my-app-list).
5. Clear Play Store and Play Services data.
6. Reboot once.
7. Install older version of WhatsApp.
- [this](https://www.apkmirror.com/apk/whatsapp-inc/whatsapp/whatsapp-messenger-2-25-5-74-release/) | [or this](https://www.apkmirror.com/apk/whatsapp-inc/whatsapp/whatsapp-messenger-2-25-3-76-release/whatsapp-messenger-2-25-3-76-android-apk-download/download/?key=6665b92d42a7f91df2abaec9bfb591a74649c8d5&forcebaseapk=true) | [ or this version of WA Business ](https://www.apkmirror.com/apk/whatsapp-inc/whatsapp-business/whatsapp-business-2-25-4-75-release/)
8. Try to setup WhatsApp now.😎

> Once setup successfully you can update WhatsApp from the playstore as usual.


***


``` bash
Other versions working after spoofing bootloader unlocked status:
WhatsApp: [2.25.1.xx, 2.25.2.xx, 2.25.3.xx, 2.25.4.xx, 2.25.5.xx, 2.25.6.xx]

Business: [2.25.1.xx, 2.25.2.xx, 2.25.3.xx, 2.25.4.xx, 2.25.5.xx, 2.25.6.xx]
```