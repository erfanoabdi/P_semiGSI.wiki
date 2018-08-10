# Redmi Note 5 Pro - whyred

## Hardware Support

* Camera:
> Both rear and front cameras works fine along with auto flash sync and the native flashlight toggle works as well.

* Double Tap to Wake (DT2W):
> Working, but check the fix below in the additional installation notes.

* Speaker / Microphone
> Both work perfectly fine

* Bluetooth
> Pairs and connects, haven't tested with a Bluetooth headset yet.

* Wifi
> Wifi works fine, no issues

* SIM / Mobile Data / ingoing voice calls / outgoing voice calls
> Dual SIM working fine (Used a 4G and a 3G sim).

> Incoming calls, Outgoing calls and SMS working on both sims.

> Dual 4G VolTE working, i.e. can use two 4G (VoLTE also) sims at once.

* VoLTE
> Full VoLTE support.

* Fingerprint Reader
> Works fine with fpc scanner but not goodix, doesn't forget fingerprint after multiple reboots.

* GPS
> Seems to work fine tested with GPS test app and it does register 3D fix.

* IR Sensor
> Working fine. Tested to control TV and AC.

* 3.5mm audio jack
> Working fine

***
## Working Tested Vendors

Booted on Patched vendor zip by Vasishath & Shahan Mik3 (recommended)
> Download link:- https://forum.xda-developers.com/showpost.php?p=77129591&postcount=101

***
## Additional Installation Notes

> Rooted using Magisk-v16.6(1662).zip Link https://t.me/PsemiGSI/18656

> To enable Double Tap to Wake, in the following location,
"/sys/devices/soc/c175000.i2c/i2c-1/1-0020/input/input2/wake_gesture"
open the file wake_gesture and change the value to 1 it resets to 0 after reboot.

> Or type this on terminal: echo 1 > /sys/devices/soc/c175000.i2c/i2c-1/1-0020/input/input2/wake_gesture

> Or flash the following file to enable the feature permanently even after reboot, https://tg-go.noyes.in/i/BQADBQADRwAD5lAgV6oVOuNdXIM4Ag/fe2062315b1ec3a6497219ab45348845/1533928189

***
## Additional Notes

> (Gesture) Lift to check phone doesn't work

> (Gesture) Swipe fingerprint for notifications doesn't work. Apparently our hardware doesn't support the gesture feature.

***


## Tested By:
* @shashankm28 - P-DP3-sGSI - 2018/07/15
* @faiyazsheth - P-DP3-sGSI - 2018/07/18

Template created by @zguithues