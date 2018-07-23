# cedric - Moto G5

## Hardware Support

* Camera:
> Tried on old blobs, without success because of missing lib
> Oreo blobs will be tested
> libskia is missing
> with the oreo blobs, libskia was still missing
> added libskia from O, libicuuc from O, and libicui18n from O. libutils, libui, libgui, and android.frameworks.sensorservice needed to be taken from O too, instead of P. All libs were renamed and haxed accordingly. libmot_gpu_mapper and camera hal had to be haxed to use the right libs, and after this cameraserver starts, and adds both cammeras. when trying to open an camera app, mm-qcamera-daemon dies, and the viewfinder becomes black.

* Speaker / Microphone
> Works without more workarounds

* Bluetooth
> Works partially without more workarounds
> Gets disconnected from time to time

* Wifi
> Works without more workarounds

* SIM / Mobile Data / ingoing voice calls / outgoing voice calls
> Ril doesnt work, and probably will work with the same fixes as griffin
> Probably other moto devices from the 8996 family will have the same problem
> Works fine on newer post gsi zips

* VoLTE
> Never tried

* Fingerprint Reader
> Fingerprint doesnt work because somehow android.hardware.biometrics.fingerprint@1.0 is missing
> Probably will work if the P gsi is flashed again (?)
> Needs to be tested on the new postgsi zips which should fix this

> FIX: Take android.hardware.biometrics.fingerprint@2.1.so from 8.1 system/lib and place it into vendor/lib fingerprint will work then , this is needed because on p only the 64bit variant is included and our fingerprint hals/blobs are 32bit

* 3.5mm audio jack
> Not tested

***
## Working Tested Vendors

_tested and booted on lineage soham vendor_
_will be tested on lineage built using common vendor_
_working on the common vendor_

***
## Additional Installation Notes

_None_

***
## Additional Notes

_Treble is still not avaible to the general public because camera didnt work. Camera now works on the common vendor, but because wifi doesnt work on it, it needs to be fixed before release_
_wifi works now on treble. will be released soon_
_FUSE somehow cant mount sdcard, so a lot of stuff is broken. SDCardFS will be tested, and should work hopefully_


***


## Tested By:
* Pedro Kalil - 14/07;16/07

Template created by @zguithues