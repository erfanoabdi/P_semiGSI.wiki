# OnePlus 5T - dumpling

# Notes on Official Treble implementation
While the 5T does have official treble support from the OEM, as of right now, the official treble implementation is NOT supported. It is mandatory for you to install the latest Mokee ROM nightly from their official website before flashing this GSI.

# Encryption
It has recently occurred to me that, according to `@gpoverkill`, that formatting data is NOT necessary at all. You just need to remove the lock screen PIN/password/pattern (i.e set lock to swipe or no lock) for the encryption to reset to default password. This should be done BEFORE flashing Mokee. You still need to flash the noverity zip after flashing Mokee.

## Hardware Support

* Camera
> Working including OOS Camera and GCam, quality may be potato for OOS Camera but it's pretty good with GCam.

> Proprietary stuff like portrait mode will not be working in OOS Camera.

> Front camera working on OOS Camera, but it is NOT working on GCam.

> Front cam fix and settings force close fix for GCam here: https://gist.github.com/ZeroInfinityXDA/ad7fed1f2f6e6b0e257cea4a87586fdd

> Add `persist.camera.HAL3.enabled=true` to your vendor build.prop so apps with their own camera implementation can work. **WARNING: THIS WILL BREAK YOUR DEDICATED CAMERA APPS!!!**

* Speaker / Microphone
> Working with no issues.

* Bluetooth
> Working with no issues (including Audio).

* NFC
> Working with no issues (including G Pay if you have Magisk installed)

* Wifi
> Working with no issues.

* SIM / Mobile Data / ingoing voice calls / outgoing voice calls
> 2G - 4G+ working with no issues.

> in-call audio is working with the in-call audio fix.

> SMS working with no issues.

* VoLTE
> There is a VERY UNSTABLE fix (originally intended for mido) which makes VoLTE work for the 5 and 5T. HOWEVER, it makes the overall ROM unstable. If you complain in the official P GSI telegram group, we will laugh at you. **PLEASE MAKE A BACKUP OF YOUR SYSTEM AND VENDOR IMAGE IN TWRP BEFORE PROCEEDING!!!**

> This is where it gets confusing, the source of this was by `shaanu` on XDA, who posted a youtube video about the fix here: https://www.youtube.com/watch?v=Hmy_p-D8Z5c (gdrive zip for the fix in the description)

> The zip says it is a fix from mido, so if anyone can find the original source for this, I would greatly appreciate it and will be providing the proper credits for this fix asap.

> `@jelousdogs` and `@gpoverkill` on telegram has **confirmed that the fix is working on their OP5T and OP5 devices.** They have confirmed that quite a few bugs will occur (such as FCs) when flashing, but VoLTE is working with outgoing calls.

> Right now, you have to choose between ROM stability or VoLTE.

> Again, if you come to us saying something else gets bugged with this fix, we will laugh at you and most likely warn/ban you from the telegram group.

* Fingerprint Reader
> Working, swipe down notification gesture isn't but that's a bug on all the GSIs on the 5T.

* 3.5mm audio jack / USB Audio
> Working but no HiRes API support.

> USB Audio not working with USB Audio Player Pro but works fine with most music players.

* USB OTG
> Working with no issues.
***
## Working Tested Vendors

> Mokee ROM

***
## Custom kernel

> See here: https://t.me/treskmodupdates

***
## Additional Installation Notes

[If you are stuck, read this post for step-by-step installation.](https://forum.xda-developers.com/showpost.php?p=77078240&postcount=14)

***
## Known Bugs

> Dash charger will charge, but after a few seconds/minutes, the device stops recognising as charging. However, the battery will continue to rise. Watch out because you risk overcharging if you leave it charging at 100% as usually chargers stop at that level, and since the device/charger doesn't know if it's charging or not, it might not stop when the battery is at 100%.

***
## Reverting back to OxygenOS

> Those who wants to revert back to oos should go through the steps below

> `1. Wipe System/Data/Cache in TWRP
   2. Flash full oos zip (Not the incremental one)
   3. Format data
   4. Reboot`


***
## Workarounds
> [**Alert Slider**](https://play.google.com/store/apps/details?id=com.seveilith.alertslider)

> To set up Voice Match, you need to set your system language to English. Then you can switch it back and still use voice match.

## Tested By:
* Name - Version - Date
> haikalizz - P-PR1-sGSI - 2018/08/09

> ZeroInfinity - P-DP5-sGSI - 2018/07/25

> ZeroInfinity - P-DP4-sGSI - 2018/07/20

> ZeroInfinity - P-DP3-sGSI - 2018/07/15

Template created by @zguithues