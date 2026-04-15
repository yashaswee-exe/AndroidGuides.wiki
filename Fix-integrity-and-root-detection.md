
> [!Important]
> If you are using any custom ROMs, make sure to disable any integrity fix spoof that comes with the ROM (if any). (Assuming you have already tried this and it is not fixing the integrity.)

### Checking integrity:

1. Open Play Store.
2. Tap on your profile and open Settings.
3. Open About.
4. Tap multiple times on Play Store Version
5. Open General.
6. Open Developer Options.
7. Click on "Check Integrity".

***

### Installing required modules:
* [ReZygisk](https://github.com/PerformanC/ReZygisk/releases) (If failing, try [Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext/releases))
* [Play Integrity Fix Fork](https://github.com/osm0sis/PlayIntegrityFork/releases)

### Configuring PlayIntegrityFix
* Open Modules tab in KernelSU/Magisk manager.
* On the PIF module, tap Fetch pif.json to retrieve the config file.

> [!Note]
> Check integrity now, if you already have atleast 2 green ticks aka device integrity, you can skip the below "Configuring TrickyStore" steps.

### Configuring TrickyStore:
> If your integrity is not fixed using above mentioned PIF Module follow this.
* Install these modules:
  * [Tricky Store](https://github.com/5ec1cff/TrickyStore)
  * [Tricky Store Add-On](https://github.com/KOWX712/Tricky-Addon-Update-Target-List)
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

Your integrity should be fixed now. You can check integrity using [this app](https://play.google.com/store/apps/details?id=gr.nikolasspyr.integritycheck).

***

### Follow [this guide](https://github.com/yashaswee-exe/AndroidGuides/wiki/Hide-root-detections) to hide root detections/ modifications.

***