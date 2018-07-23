# [Xiaomi Mi 5s] - [capricon]

## Hardware Support

* Camera:
> GCAM and Open Cam work. No portrait mode though

* Speaker / Microphone
> Works perfectly fine. (Requires incall2.zip to fix incall audio)

> Works perfect without incall2.zip in P DP4

* Bluetooth
> Perfect

* Wifi
> Perfect, Dirty flash may cause incorrect mac

* SIM / Mobile Data / ingoing voice calls / outgoing voice calls
> Working

* VoLTE
> Broken

* Fingerprint Reader
> Perfect

> Works good after flashing FP fix

> Perfect

* 3.5mm audio jack
> Working

***
## Working Tested Vendors

https://forum.xda-developers.com/mi-5s/how-to/miui108-5-25-t3809916
+
https://androidfilehost.com/?w=files&flid=252993

After flashing https://androidfilehost.com/?w=files&flid=252993 I installed https://forum.xda-developers.com/project-treble/trebleenabled-device-development/experimental-phh-treble-t3709659 and then processed instructions

***
## Additional Installation Notes

Install incall2.zip to fix incall audio

Install lagfix to fix lag after installing GMS

P DP4 don't need incall2.zip to fix incall audio

***
## Additional Notes
MTP doesn't work even with the current workaround

MTP works good

(DP4/DP3(?)) After reboot, fingerprint will lost, you need to enroll fingerprint again.

If you face "Enrollment was not complete" when you enroll fingerprint, enter /data/system/user/0/fpdata and delete files in this folder, and delete /data/system/user/0/settings_fingerprint.xml, after that, reboot and enroll fingerprint again, it should work.

***


## Tested By:
* Mustafa Güçlü - land - 17/7/18 (DD/MM/YY) (IST)
* Shishkov Dmitriy - land - 16/7/18 (DD/MM/YY) (GMT/UTC + 5)
* John He - capricorn - 23/7/18 (UTC +8)

Template created by @zguithues