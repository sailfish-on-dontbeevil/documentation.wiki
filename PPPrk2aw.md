# Update rk2aw and u-boot on the Pinephone Pro

This is a quick guide on how to install Megi's rk2aw and u-boot to the SPI flash on the Pinephone Pro.
Start by reading:
* https://xff.cz/kernels/bootloaders/ppp/README
* https://xff.cz/kernels/bootloaders/ppp/rk2aw/README  
to understand what this project does.

The installation process is to download the installer, extract it and run the install script
```
devel-su
curl -O https://xff.cz/kernels/bootloaders/ppp.tar.gz
tar -xvf ppp.tar.gz
cd ppp
./spinor-flash-initial-setup.sh
```
then reboot
On boot there will be a new boot menu, the first button will boot the device.
