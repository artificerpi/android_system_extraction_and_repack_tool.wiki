Sometimes, we cannot update Nexus 5X OTA automatically (such as if you happen to be in China, and there are some network issues), so we need to upgrade OTA manually.

1. Download OTA from official OTA release site: https://developers.google.com/android/ota?hl=zh-cn#bullhead

2. Enable develop-debug mode on your phone, and connect to it in your computer with adb ready.

3. Run `adb reboot recovery`, then holding power button and press volume up button to reboot to `Android Recovery`.
4. Select menu `Apply update from ADB`. （If you are downgrading, do wipe data before apply sideload)

5. Now run `adb sideload PATH-TO-THE-OTA-FILE` to start updating your phone.

6. After the `sideload` finished, reboot it to finish upgrading.

