# OnePlus 5 - cheeseburger

# Notes on Official Treble implementation
Official Treble does **not** work, you will need to use the Treble implementation by MoKee. You must be decrypted.

## Hardware Support

* Camera
> Working

* Speaker / Microphone
> Working

* Wifi
> Working

* Bluetooth
> Working (file transfer and audio tested)

* NFC
> Working

> Tested Google Pay - Working

* SIM / Mobile Data / ingoing voice calls / outgoing voice calls
> Working

> SMS working with no issues.

* VoLTE
> Go away

* Fingerprint Reader
> Working

* GPS
> Working

* 3.5mm audio jack / USB Audio
> Working

OTG

> Working

***
## Working Tested Vendors

> MoKee

***
## Additional Installation Notes

[If you are stuck, read this post for step-by-step installation.](https://forum.xda-developers.com/showpost.php?p=77078240&postcount=14)

***
## Known Bugs

> MTP isn't working. Use TWRP as a workaround.

> ADB (+ high CPU usage; TURN OFF ADB IN DEVELOPER SETTINGS)

***
## Additional information
The ROM was super stuttery with the stock kernel. Shameless plug for my own kernel.
https://github.com/timocapa/rfk-treble-zips/raw/master/test/RenderFlash-Treble-P-1.3.zip

## Workarounds
> Alert Slider: https://play.google.com/store/apps/details?id=com.seveilith.alertslider

> **ADB Fix:** Add `sys.usb.ffs.aio_compat=1` to /vendor/build.prop and reboot!

## Tested By:
* Name - Version - Date
> Timo- P-DP4-sGSI - 2018/07/20

Template created by @zguithues