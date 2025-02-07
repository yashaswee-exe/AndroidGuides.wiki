# Install the following modules:
• Zygisk Next (https://github.com/Dr-TSNG/ZygiskNext)
• Zygisk A# Install the following modules:ssistant (https://github.com/snake-4/Zygisk-Assistant) 
• Play Integrity Fix  (https://github.com/chiteroman/PlayIntegrityFix) 
• Tricky Store (https://github.com/5ec1cff/TrickyStore)
Your integrity should be fixed now.

## OPTIONAL BUT RECOMMENDED:
### Some apps scan your installed app list for rooted apps and root managers you can setup Hide My App List (https://t.me/AlphaFilesRepo/159) and add KernelSU/Magisk Manager in a template.


### If apps are giving you warning/errors about developer options, USB debugging mode or wireless debugging mode.

- Install LsPosed (https://github.com/mywalkb/LSPosed_mod/releases).
- Install IAmNotADeveloper (https://github.com/Xposed-Modules-Repo/xyz.xfqlittlefan.notdeveloper) Lsposed module.
- Go to LspPosed > IAmNotADeveloper  > Select the apps those that are giving you such warning.
- Force stop the target apps and viola.

### If some apps are still not working, you can try adding apps in target.txt
- Use a root file browser, navigate to 
/data/adb/tricky_store/target.txt
- Edit target.txt file and paste package names of the app that usually detects root, followed by an exclamation mark (❗️)
- For example, I added the following in the target.txt file.
com.sbi.lotusintouch!
com.csam.icici.bank.imobile!
com.microsoft.teams!
- Save the file, force stop the app you are trying to fix, reboot & reinstall.
