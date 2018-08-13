# [Xiaomi Mi A1] - [tissot]

## Installation instructions
> Visit [this XDA thread](https://forum.xda-developers.com/mi-a1/how-to/guide-install-android-p-dp3-mi-a1-t3817937) for the full instructions on how to install as well as several minor fixes and screenshots.

## Notes
> Please visit [this gist](https://gist.github.com/joeyhuab/8fe7d671fd8a1746396a7508ab3d3128) first before reporting further bugs in the [Telegram channel](https://t.me/tissotpsemigsi).

## Hardware Support (as of July 28)

* Camera / Flashlight:
> Working, Gcam FC in settings, panorama, lens blur on DP4

* Speaker / Microphone
> Working (if mic is not working, look in Additional Notes bellow for fix)

* Bluetooth
> Working, Wi-Fi sometimes drops out when BT is on

* Wi-Fi
> Working

* SIM / Mobile Data / ingoing voice calls / outgoing voice calls
> Working, does not need incall sound fix

* VoLTE
> Working

* Fingerprint Reader
> Working

* 3.5mm audio jack
> Working

***
## Working Tested Vendors

 - [20180705 vendor image](https://www.androidfilehost.com/?fid=5862345805528040887) by ghpranav
 - [20180708 vendor image](https://sourceforge.net/projects/resurrectionremix-oreo/files/tissot/treble-aio/RR-O-v6.1.0-20180708-Boot-Vendor-images/) by Mountaser Halak (Resurrection Remix)


***
## Additional Installation Notes

Flash [this unofficial A/B port](https://khronodragon.com/pxdp3_arm64_ab_ALPHA.img.zip) instead of the official A only one.

SELinux must be set to **permissive** via Tissot Manager in CosmicDan's TWRP.

The 3rd post GSI zip is not required for the A/B port, and will not do anything.

Clean flash or else it will have fc's

***
## Additional Notes

Stable, very smooth.
If mic recording is not working (google voice search, google assistant or other apps) you need to flash in fastboot latest 8.1 July modem from XDA (https://forum.xda-developers.com/mi-a1/themes/twrp-baseband-modem-april-stock-rom-t3777901).

***

## Tested By:
* kdrag0n - pxdp3_arm64_ab_ALPHA.img.zip - 2018/07/15 [Initial test, fixed camera]
* joeyhuab - provided full installation instructions - 2018/07/19 [Helped fix Bluetooth, Fingerprint, VoLTE]
* byron641 - beta tester and trying to fix bugs - 19/07/2018 [testing beta_2]

Template created by @zguithues