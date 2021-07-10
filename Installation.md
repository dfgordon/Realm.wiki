Notes on Apple \]\[
===================

* The `FP` prompt, `]`, allows input of AppleSoft BASIC and operating system commands.
* The `INT` prompt, `>`, allows input of Integer BASIC and operating system commands.
* DOS 3.3 was the operating system on early models. It uses a flat filing system.
* ProDOS was the operating sytstem on later models. It added directories and bigger disks.
* Disk drives are plugged into *cards*, which are inserted into numbered *slots*.
* By convention, slot 6 is for floppy drives, and slot 7 is for hard drives.
* From either BASIC prompt, type `PR#6` to boot to slot 6, drive 1, `PR#7` to boot to slot 7, drive 1, etc..

Installing on Emulators
=========================

First install an emulator on the modern computer, such as `AppleWin` or `Virtual ][`.  Then click on the links to the disk images in the [latest release](https://github.com/dfgordon/Realm/releases/latest) to download them.

If you want to use ProDOS (recommended), virtually insert the 800K floppy into a suitable emulated drive. In `Virtual ][`, this is done by attaching an `OmniDrive`.  In `AppleWin`, use the `Disks` tab in the configuration window to configure the 800K floppy as a hard drive.

If you want to use DOS 3.3, virtually insert the setup disk image into the emulated `disk ][` drive, which will be available by default in either `AppleWin` or `Virtual ][`.

In either case set the emulator to use a color monitor (it may default to monochrome), then command the emulator to boot the virtual computer (there should be a button).

Installing on Vintage Computers
===============================

*Realm* has been tested on vintage hardware.  The available setup is an Apple //e (unenhanced) with 64K of RAM, but *Realm* should work on a 48K Apple \]\[ plus or higher.  The main question is what sort of data storage device to use.  Options that have been tested are as follows.

MicroDrive Turbo
================

This is probably the most playable.

If you have the MicroDrive *and* Floppy Emu, *and* your disk controller can handle 800K floppies, it is probably best to first copy the disk image to the Floppy Emu (see below), and then run a copy program on the vintage computer to move the `REALM` directory to the MicroDrive.  Otherwise, read on.

CAUTION: the following assumes there is about 600K of free space on the CF card volume.  Also, you may want to take steps to backup the MicroDrive.

The first step is to use [CiderPress](https://a2ciderpress.com/) to copy the CF card ProDOS volume to the Windows computer.  Remove the CF card from the MicroDrive Turbo, and put it in your CF card reader. If Windows offers to format the card, do **not** let it. Run CiderPress, and open the `Volume copier (open volume)` option under the `Tools` menu.  This will let you create a disk image of the volume.

Next set up an emulator (e.g. [AppleWin](https://github.com/AppleWin/AppleWin)) to boot from the ProDOS volume image you just created.  Virtually "insert" the 800K floppy disk image of *Realm* by whatever means the emulator provides (you may need to treat it as a hard drive).  Use a copy program running on the emulator to copy the `REALM` directory from the 800K floppy to the ProDOS volume (there is probably a copy program on the ProDOS volume itself).  In testing, `REALM` was copied to the root directory, but others should also work.

Finally run the `Volume Copier (open volume)` again, but this time check the write-enable box, and copy the disk image of the CF card volume back onto the CF card itself.  Eject the CF card from Windows and put it back in the MicroDrive Turbo.

Finally turn on the vintage computer and boot the MicroDrive.  If `Bitsy Bye` comes up, select the `REALM` folder, and then select `START.REALM`.  If you get a prompt type `RUN REALM/START.REALM`

Please note *Realm* requires `BASIC.SYSTEM`.

Floppy Emu
==========

This is probably the most authentic, barring real floppy disks.

To prepare the Floppy Emu is simple.  Just remove the micro-SD card from the Floppy Emu and plug it into your modern computer.  Copy the *Realm* disk images to the micro-SD card.  You can put them in their own folder if you like.  Safely remove the micro-SD card and put it back in the Floppy Emu.

Floppy Emu DOS 3.3
------------------

If you have the standard Disk II controller, you can only use 5.25 inch disk images.  As a result, you must use the DOS 3.3 version of *Realm*.  Configure the Floppy Emu for either single or dual drive emulation (dual drive is much better, but you might need a special hardware attachment from BMOW).  Virtually insert the *Realm* setup disk in drive 1 and reboot.

Floppy Emu ProDOS (untested)
----------------------------

If you have a disk controller that supports 3.5 inch floppy drives, configure the Floppy Emu for 3.5 inch drive emulation.  Insert the proDOS *Realm* disk image and reboot.  If the computer has 128K, playability can be improved by enabling the RAM disk during configuration.

Sider Hard Drive
================

In the following we assume you have some way to work with floppies, such as the Floppy Emu (or perhaps you have somehow got *Realm* onto real floppies).

We assume you have access to various disk utilities such as the ProDOS `FILER`, `COPYIIPLUS`, or the Sider utilities.

If you are missing the Sider utilities, or any other Apple \]\[ software, a wide range of disk images can be found on [Asimov](https://www.apple.asimov.net).

Sider DOS 3.3
-------------

To install on the Sider's DOS 3.3 small volume partitions, use the `Image Copy` utility provided by First Class Peripherals to copy the four *Realm* disk images to the four small volume partitions of your choice.  Then (as an example) get to the `FP` prompt and type `RUN GUTEN TAG,S7,D1,V5`, supposing the Sider is in slot 7, and the setup disk image was copied to volume 5.  When the *Realm* setup menu comes up, use the `CONFIGURE` option to assign the proper volume numbers to the four *Realm* disks (**this must be done first**).  When you deploy your party, you can reboot, get to the `FP` prompt, and type `RUN GUTEN TAG,S7,D1,V2`, assuming the master disk is volume 2.
***
As a historical note, this configuration was the *Realm* development platform at the close of the retro-era.  The use of `GUTEN TAG` in the greeting program does not come from Germany, but rather my high school German class in California.
***
Sider ProDOS
------------

To install on one of the Sider's ProDOS partitions, you must copy the `REALM` directory from the 3.5 inch floppy disk image to the Sider.  This is straightforward if you have a disk controller that supports 3.5 inch floppy drives.

If you have the standard disk II controller, copy the subdirectories onto separate 5.25 inch floppies, and then use these to reconstruct the `REALM` directory on the Sider in piecemeal fashion.

If you choose to put `REALM` on `/HARD2` (the second Sider partition), you may want to put `BASIC.SYSTEM` there as well.

If the computer has 128K, playability can be improved by enabling the RAM disk during configuration.


Vintage Test Setup Combinations
===============================

The test setup can include combinations of:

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
