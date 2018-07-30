# Moto Z Play - Addison

## Hardware Support

* Camera:
> Need some shim about libc.so(libc is crashing, also we need to remove all blobs from motorola.hardware.camera and similar, and moto mod camera blobs). Both cameras work if persist.camera.HAL3.enabled is set to 1 in /system/build.prop and /vendor/build.prop

* Speaker / Microphone
> working with no issues.

* Bluetooth
> working with no issues.

* NFC
> working with no issues.

* Wifi
> working with no issues.

* SIM / Mobile Data / ingoing voice calls / outgoing voice calls
> in-call audio is working with the in-call audio fix.
> 2G - 4G+ working with no issues.

* VoLTE
> Is broken in GSI (anyways I can't test VoLTE )

* Fingerprint Reader
> working with no issues.

* 3.5mm audio jack
> working with no issues.

***
## Working Tested Vendors

_tested and booted on XPerience 12.1 by Klozz jesus (TeamMEX)_

***
## Additional Installation Notes

Flash privapp-permissions fix https://forum.xda-developers.com/showpost.php?p=77082807&postcount=55 it will be added on DP4 but for now you need to flash it to bypass the bootanimation

***
## Additional Notes

None for the moment


***


## Tested By:
* klozz jesus (TeamMEX) @klozz - P-DP3-sGSI - 2018/07/14
* klozz jesus (TeamMEX) @klozz - P-DP5-sGSI - 2018/07/27

Template created by @zguithues