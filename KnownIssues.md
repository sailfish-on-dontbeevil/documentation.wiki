# Known Issues

## Camera
There is currently no camera app.  Megapixels uses GTK which is not built for Sailfish.  We probably need a camera app using libcamera.

## Mobile Network
SIMs which are locked with a PIN do not currently work.  Remove the PIN from the SIM before using in Sailfish.

## PatchManager
Patchmanager doesnt work in current builds, will be fixed soon.  To fix an existing install execute the following:

    devel-su
    groupadd -g 3003 inet
    usermod -a -G inet defaultuser

then reboot

## Call Routing
Currently, its not possible to route a call to the speaker or a Bluetooth Headset/Carkit