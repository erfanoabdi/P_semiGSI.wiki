# [Redmi Note 4] - [mido]

## Hardware Support

* Camera:
> Fully working in dp3. Partially Working in dp4. In the google camera only photo and video mode are working, and the front camera doesn't work in some apps like Instagram. You can flash a camera fix to fix all these bugs. Find it in the [P Semi GSI Group](https://t.me/PsemiGSI)

* Sensors
> All working

* Speaker / Microphone
> Working

* Bluetooth
> Working, but the icon is missing in the status bar. It only shows up if a device is paired.

* WiFi
> Partially Working: If you enable Bluetooth while the wifi is on, the wifi will be disabled until you reboot.

* SIM / Mobile Data / ingoing voice calls / outgoing voice calls
> All Working, optionally flash [incall sound fix](https://www.androidfilehost.com/?fid=5862345805528048703)

* VoLTE
> Not Working

* Fingerprint Reader
> Working but FP info deleted on reboot on FPC variant. (temporary workaround below)

* 3.5mm audio jack
> Working

* Vibration
> Working

* USB OTG
> Working

***
## Working Tested Vendors

> All vendor images available

***
## Additional Installation Notes

> _If you experience any issues with calls, mount system and vendor then flash [incall2.zip](https://www.androidfilehost.com/?fid=5862345805528048703)_

>If you experience any lag, flash [p-lag-fix.zip](https://www.androidfilehost.com/?fid=5862345805528050645)

>If you experience any FC on Google apps because of GMS, install this [gmscore](https://tinyurl.com/gmscor)

>For gesture-based Ambient display, flash [the Xiaomi Doze.](https://drive.google.com/open?id=1-Oy_YuGiby_1W7PrFUT0TgLBAjUk3nXE)

***
## Additional Notes

>Temporary solution for fingerprint disappears on reboot / registration error
>
>The file `/data/system/users/0/fingerprint-settings.xml` holds reference for each finger in the FP database. This file is for some reason removed every time the phone is rebooted. Deleting the FP database `/data/system/users/0/fpdata/user.db` and rebooting will allow you to set up fingerprints again, until you reboot. This is a temporary solution until the problem can be solved.

>Double tap to wake works with the AOSCP vendor.

>The build is pretty stable but if you encounter any bugs, please upload logcat to the telegram group [P semi-GSI](https://t.me/PsemiGSI)

***

## Tested By:
* xezrunner - P-DP4-sGSI - 2018/07/20
* xezrunner - P-DP3-sGSI - 2018/07/18
* LilBlinx - P-DP3-sGSI - 2018/07/19 [Initial test]
* xalexis - P-DP4-sGSI - 2018/07/21