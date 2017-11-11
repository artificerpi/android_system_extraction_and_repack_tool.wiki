**Convert HTC U11 firmware to another official version.**
- (tested in converting Mainland China version to HK  Android version: 7.1.1; Software number: 1.27.400.9)

- Environment 
Ubuntu 17.10 x86_64
ADB tools from https://developer.android.com

## Unlock bootloader
### Enable Developer options
Open Setting -> About -> Software Information -> More -> Build number.
Keep clicking `Build number`, then there will come a message that shows you have become a developer.

### OEM unlocking
Now go back to the main screen of Settings, you will find there is a new item `Developer options` inserted
Click it and enter this menu, enable `debug mode` and check the `OEM unlocking` box.

### Unlock bootloader
Go to https://www.htcdev.com/bootloader/ page and follow the official guide to unlock the bootloader.
It should be mentioned that your should register an account with your email at first (gmail recommended, I've tested with outlook, but because of security policy the bin file is corrupted when trying to download it).
Also, I've tested that you needn't reboot your phone to get the identifier token. Just connect your phone in debug mode and type `fastboot oem get_identifier_token` is okay.

One thing should be mentioned is that if you are using linux, you should set up the adb driver.
For me, I've created a file `/etc/udev/rules.d/70-android.rules` with following contents:
```
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666"
```
Then, reboot your computer to make it work. You can test it by running `sudo $(which fastboot) devices`. If you can get the information of your phone from the command line, that means it works.

When it's done, you will get the `Unlock_code.bin` file from your email attachment. Save it to somewhere (Be sure this file is not corrupted).

### Start flashing (this may delete all data of your phone)
Make sure your phone is connected to your computer with the debug mode. Also **please backup the data of your phone if needed, that's very important before staring.**

- Enter `download` mode
``` adb
adb reboot download
```
- Backup your cid and mid (optional, it may be useful if you want go back to use the original version)
``` bash
# Please save the output in somewhere
sudo $(which fastboot) oem readcid
sudo $(which fastboot) oem readmid
```
- flashing
``` 
## Run this command for twice and make sure the output message is right
sudo $(which fastboot) flash unlocktoken Unlock_code.bin
```

## Get your phone rooted
- flash twrp
Download twrp recovery image from its official site: https://twrp.me/ , then flash recovery image with this command in `download mode`:
``` bash
sudo $(which fastboot) flash recovery twrp.img
```

- MagiskManager
Download Magisk Manager apk from its github release page: https://github.com/topjohnwu/MagiskManager and install it in your phone.
It will try to download the Magisk zip file which you will use to root your phone later.

Reboot to `recovery mode` and use twrp to install this patch file. 
Then reboot to use MagiskManager to root your phone.

## S-OFF
- sunshine
Download and install sunshine to make your phone S-OFF: http://theroot.ninja/download.html .

Note that you need to pay 25$ for using their services.

## Change `cid` and `mid` of your phone
In `download mode`, run following commands

- If you want your phone restore `OEM locked`, run following commands in S-OFF state:
``` bash
# this may also delete your data
sudo $(which fastboot) oem lock
```

## Flash the official RUU
Download the right official RUU file (corresponding to the current cid and mid for your phone) and put it in an sd card, then reboot to download mode to flash it.

Be cautious to use RUU from unofficial sites, it may make the flash fail, and you phone can not boot.

If this unfortunatelly happens, try to flash the twrp recovery and the third ROM (I've tested this http://venomroms.com/downloads-htc-u11/ ROM file when fashing failed with a wrong Taiwang version ROM).

## Problems and solutions
- SetupWizard

Sometimes if you have flashing a rom but your phone stopped at the setup wizard to get upgrade(maybe it's a bug), you can run following commands to remove the SetupWizard app:
```
adb reboot recovery
adb shell mount /system
adb shell rm -rf /system/priv-app/SetupWizard
adb shell mv /system/priv-app/LineageOSSetupWizard /sdcard
```
or just disable it with: `ro.setupwizard.mode= DISABLED`

