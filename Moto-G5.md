# cedric - Moto G5

## Hardware Support

* Camera:
> Needed of a shim for libgui, libutils,libskia needed to be haxed to use updated icu functions, and some blobs needed to be taken from sanders.

> Only video recording doesnt work now

* Speaker / Microphone
> Works without more workarounds

* Bluetooth
> Works without more workarounds

* Wifi
> Works without more workarounds

* SIM / Mobile Data / ingoing voice calls / outgoing voice calls
> Works fine on newer post gsi zips

* VoLTE
> Never tried

* Fingerprint Reader
> Fingerprint doesnt work because somehow android.hardware.biometrics.fingerprint@2.1 is missing

> FIX: Take android.hardware.biometrics.fingerprint@2.1.so from 8.1 system/lib and place it into vendor/lib fingerprint will work then , this is needed because on p only the 64bit variant is included and our fingerprint hals/blobs are 32bit

* 3.5mm audio jack
> Not tested

***
## Working Tested Vendors

_tested and booted on lineage soham vendor_
_; booted and working on the common vendor_

***
## Additional Installation Notes

_Cedric POST-sGSI needs to be flashed to fix fingerprint, and camera._

***
## Additional Notes

_SDCardFS is needed for sdcard to be mounted on P. Comes enabled by default on cedric kernel_

_DP4 and DP5 dont boot because of changes on surfaceflinger and relative libs_

***

## Tested By:
* Pedro Kalil

Template created by @zguithues