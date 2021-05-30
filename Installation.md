Installing on Emulators
=========================

Click on the links to the disk images in the [latest release](https://github.com/dfgordon/Realm/releases/latest) to download them.

If you want to use DOS 3.3, you merely have to (virtually) insert the setup disk image into the emulated `disk ][` drive, which will be available by default in either `AppleWin` or `Virtual ][`.  Then boot the virtual machine.

If you want to use ProDOS (recommended), you may have to configure the emulator to treat the 800K floppy as a hard drive.  If using `Virtual ][`, this is done by setting up an `OmniDrive`.  For `AppleWin`, use the `Disks` tab in the configuration window to setup the virtual hard drive.

Installing on Vintage Computers
===============================

*Realm* has been tested to some extent on vintage hardware.  The available setup is an Apple //e (unenhanced) with 64K of RAM.  The test setup can include combinations of:

1. Orbital Systems CP/M card
2. Disk II controller
3. First Class Peripherals disk controller
4. Standard 80 column card
5. [MicroDrive Turbo](https://wiki.reactivemicro.com/MicroDrive/Turbo)

The available peripherals are:

1. [Floppy Emu](https://www.bigmessowires.com/floppy-emu/)
2. Sider Hard Drive (still working!)
3. CH products joystick (still working!)

Real floppy drives are not available for testing.  I do still have a few disks, but no idea of their status.

MicroDrive Turbo
================

This is probably the most playable.

To install you need a Compact Flash (CF) card reader, an emulator, and [CiderPress](https://a2ciderpress.com/).  The basic idea is to "simply" copy the `REALM` directory from the 800K floppy disk image to the ProDOS volume on the CF card.

CAUTION: the following assumes there is about 600K of free space on the CF card volume.  Also, you may want to take steps to backup the MicroDrive.

The first step is to use [CiderPress](https://a2ciderpress.com/) to copy the CF card ProDOS volume to the Windows computer.  Remove the CF card from the MicroDrive Turbo, and put it in your CF card reader. If Windows offers to format the card, do **not** let it. Run CiderPress, and open the `Volume copier (open volume)` option under the `Tools` menu.  This will let you create a disk image of the volume.

Next set up an emulator (e.g. [AppleWin](https://github.com/AppleWin/AppleWin)) to boot from the ProDOS volume image you just created.  Virtually "insert" the 800K floppy disk image of *Realm* by whatever means the emulator provides (you may need to treat it as a hard drive).  Use a copy program running on the emulator to copy the `REALM` directory from the 800K floppy to the ProDOS volume (there is probably a copy program on the ProDOS volume itself).  In testing, `REALM` was copied to the root directory, but others should also work.

Finally run the `Volume Copier (open volume)` again, but this time check the write-enable box, and copy the disk image of the CF card volume back onto the CF card itself.  Eject the CF card from Windows and put it back in the MicroDrive Turbo.

Finally turn on the vintage computer and boot the MicroDrive.  If `Bitsy Bye` comes up, select the `REALM` folder, and then select `START.REALM`.  If you get a prompt type `RUN REALM/START.REALM`

Floppy Emu
==========

This is probably the most authentic, barring real floppy disks.

This was tested using the DOS 3.3 version of *Realm*, with the Floppy Emu hooked up to the Disk II controller.  In this configuration, unfortunately, it seems only a single drive can be emulated, so there is more emulated disk swapping during game play than one would like.

To use the Floppy Emu is simple.  Just remove the micro-SD card from the Floppy Emu and put it in your modern computer.  Copy the four *Realm* DOS 3.3 disk images to the micro-SD card.  You can put them in their own folder if you like.  Boot the vintage computer from the setup disk image.

Sider Hard Drive
================

Not useful at present.  It is configured with only CP/M and DOS 3.3 partitions (DOS 3.3 works by utilizing many 140K "volumes").  While there is a provision for ProDOS, I do not know how to create the partition, given what is available today.

As a side note, this is the device that *Realm* was recovered from, and was designed to run on.  This is one reason the game had to be reworked, since a DOS 3.3 hard drive configuration would be irrelevant to almost everyone, I believe.
