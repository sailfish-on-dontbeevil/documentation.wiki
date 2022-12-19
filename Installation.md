# Installation

Currently supported installation modes are:
 * Pinephone / Pinetab : EMMC or SD Cards
 * Pinephone Pro       : SD Card

For the Pinephone and Pinetab, UBoot will be installed on the installation drive.  For the PinephonePro, the user should install Towboot to the device before installing Sailfish.

If installing onto the Pinephone EMMC, boot the device using JumpDrive (see https://wiki.pine64.org/index.php/PinePhone_Installation_Instructions) for instructions on how to do this.

To install the latest release of SailfishOS, use our script "flash-it.sh" available from https://github.com/sailfish-on-dontbeevil/flash-it/blob/master/flash-it.sh .  Download the script and run it with bash:
  bash ./flash-it.sh

You can pass the -h parameter to list the supported options, but this is not normally required.

Running the script will first check that all required programs are available, and if not it is up to the user to install them.  The rest of the installation will operate as:
 1. Menu is displayed asking for user to choose the appropriate device
 2. Installation files are downloaded (uboot and rootfs)
 3. A list of block devices is displayed and the user is asked to enter the installation device
    This will typically be /dev/sdX for the EMMC or /dev/mmcblkX for an SD card
 4. The chosen device is wiped, partitions are created and filesystems created
 5. Installation files are written to the new partitions
 6. Some questions are asked about the installation, answer these questions with y/n

After installation you should be able to reboot the device and boot into the operating system.  For the first-boot guide see [[FirstBoot]].
