# OnePlus 5T - dumpling

# Notes on Official Treble implementation
While the 5T does have official treble support from the OEM, as of right now, the official treble implementation is NOT supported. It is mandatory for you to install the latest Mokee ROM nightly from their official website before flashing this GSI. DECRYPTION IS A MUST IN ORDER TO GET THIS BOOTING ON THIS DEVICE!!!

## Hardware Support

* Camera
> Working including OOS Camera and GCam, quality may be potato for OOS Camera but it's pretty good with GCam.

> Proprietary stuff like portrait mode will not be working in OOS Camera.

> Front camera working on OOS Camera, but it is NOT working on GCam.

* Speaker / Microphone
> Working with no issues.

* Bluetooth
> [**DP3**] Working with no issues (including Audio).

> [**DP4**] Possible connection issues.

* NFC
> Working with no issues (including G Pay if you have Magisk installed)

* Wifi
> Working with no issues.

* SIM / Mobile Data / ingoing voice calls / outgoing voice calls
> 2G - 4G+ working with no issues.

> in-call audio is working with the in-call audio fix.

> SMS working with no issues.

* VoLTE
> Not working.

* Fingerprint Reader
> Not even detected, no option to enrol fingerprints.

> See Workarounds at the bottom of this page for the fix.

* 3.5mm audio jack / USB Audio
> Working but no HiRes API support.

> USB Audio not working with USB Audio Player Pro but works fine with most music players.

* USB OTG
> Working with no issues.
***
## Working Tested Vendors

> Mokee ROM

***
## Additional Installation Notes

[If you are stuck, read this post for step-by-step installation.](https://forum.xda-developers.com/showpost.php?p=77078240&postcount=14)

***
## Known Bugs

> MTP isn't working, see below for fix.

> ADB is detected but when doing "adb devices", it will stay on the "connected" status so you can't issue any adb commands via PC.

***

## Workarounds
> [**Alert Slider**](https://play.google.com/store/apps/details?id=com.seveilith.alertslider)

> [**Swipe FP Down for Notifications**](https://play.google.com/store/apps/details?id=com.ztc1997.fingerprint2sleep): Map single touch to toggle notifications in the app.

> **Fingerprint Scanner Fix:** rename fingerprint.goodix.so in /vendor/lib64/hw to fingerprint.qcom.so and reboot!

> **ADB Fix:** Add `sys.usb.ffs.aio_compat=1` to /vendor/build.prop and reboot!

> **MTP Fix:** Join the official telegram group and type `#mtpfix` in the chat. Flash the zip over and reboot.


## Tested By:
* Name - Version - Date
> ZeroInfinity - P-DP4-sGSI - 2018/07/20

> ZeroInfinity - P-DP3-sGSI - 2018/07/15

Template created by @zguithues