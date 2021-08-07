Deployment
==========

This page is for anyone modifying the code (if you do so, please understand the terms of the license).  If you just want to play the game see [Installation](https://github.com/dfgordon/Realm/wiki/Installation).

Deployment (as opposed to installation) means creating disk images from modern-side organizational structures.  The latter is something like "project source," except that nothing is ever compiled (although the BASIC is tokenized by the virtual computer).

DOS 3.3 Deployment Workflow
===========================

This is the workflow for deployment to four 5.25 inch floppy disks, using DOS 3.3.  The workflow requires `Virtual ][` on Macintosh.

1. Prepare four disk images as follows:
    * `realm-dos33-master.DO` (disk0), bootable with greeting program `GUTEN TAG`
    * `realm-dos33-dungeon.DO` (disk1), a blank disk, *really* blank, do not include DOS
    * `realm-dos33-monster.DO` (disk2), a blank disk, *really* blank, do not include DOS
    * `realm-dos33-setup.DO` (disk3), bootable with greeting program `GUTEN TAG`
2. The content of the greeting program is not important, as it will be overwritten.
3. Put the disk images in the `disk folder` associated with `Virtual ][`
4. Put `DOS33 Master.DO` (get from internet) in the `disk folder` associated with `Virtual ][`
5. Edit the `realm_path` variable in `deploy-all-dos33.scpt`.
6. Run the `deploy-all-dos33.scpt` script.  This reads all files from the Mac, enters them line by line into the virtual machine, and saves them onto the appropriate deployment disk images.  A dialog allows you to choose which elements to deploy.
    * A full deployment takes 10-15 minutes on my Mac mini (2014)
    * For a fresh deployment, select everything except `clean first`
    * Selecting `init/clean for distribution` will delete any parties, so if your party data is important, export it before doing this.

ProDOS Deployment Workflow
==========================

This is the workflow for deployment to a 3.5", 800K bootable floppy disk.  This requires `Virtual ][` on the Macintosh.

As a historical note, the very last model in the line, the Apple //c plus, was the only model that supported 3.5", 800K floppies out of the box.

1. Prepare a single 800K disk image with the following structure:
     * Volume name `REALM.DISK`
     * Copy files `PRODOS` and `BASIC.SYSTEM` to the root directory
     * Create a directory `REALM`
        * Add subdirectories `MAPS`, `XMAPS`, `MONSTERS`, `PARTIES`, `BIN`, `PROG`
2. Put the disk image in the `disk folder` associated with `Virtual ][`
3. Put a ProDOS 140K disk image called `prodos-basic.po` in the `disk folder`.  This disk can be any disk that presents the `FP` prompt upon booting.
4. Create a `Virtual ][` configuration with an `OmniDrive` and a `DISK ][`, call it `omni.vii`, and put it in the `disk folder`.
5. Edit the `realm_path` variable in `deploy-all-prodos.scpt`.
6. Run the `deploy-all-prodos.scpt` script.  This works the same as the DOS 3.3 version, only it is a bit simpler since there is no duplication across multiple disks.

Gotchas
=======

* If you are editing `text.json` in order to change monologues or troves, don't forget to run `realm-map-writer.py` to write the changes back to the native binaries.  This presupposes that the full set of JSON files have been created using `realm-map-reader.py`.
* Python scripts assume the directory structure `~/Documents/appleii/Realm`


Deployment from Windows
=======================

It is possible to do the deployment on Windows, but this process is painful, was abandoned early, and is not up to date.  For reference the basic procedure is sketched here.

Windows to DOS 3.3
------------------

For binary or text files, one can use `CiderPress` to write into the disk images.

1. Run the `stage-binaries-dos33.py` script.  This gathers machine code, map files, and artwork, and puts them into four directories in correspondence with the four disks.
2. Use `CiderPress` to copy the contents of the directories onto the corresponding disk images.  Use multiple selection to copy all the files for a given disk at once.
3. Use `CiderPress` to remove the `.TXT` extension from the text files

For the BASIC programs, they must be copied one at a time to a "staging image" via `CiderPress`, and then transferred to the deployment images using vintage computing procedures.  In particular, the BASIC programs `DEPLOY0`, `DEPLOY1`, and `DEPLOY2`, are used to generate `EXEC` scripts, which in turn create the relocated BASIC "binaries" on the deployment disks.  However, *the BASIC script generators are not up to date*.

Windows to ProDOS
-----------------

For ProDOS, there is no need for the python script, since the ProDOS directory structure already mirrors the repository organization.  In particular,

* Windows side `basic-dos33/DD.TXT` and `TITLE.PIC` go to the `REALM` (remove `.TXT`)
* Windows side `arrinea-maps` goes to `REALM/MAPS`
* Windows side `exo-maps` goes to `REALM/XMAPS`
* Windows side `artwork-squeezed` goes to `REALM/MONSTERS`
* Windows side `machine-code` goes to `REALM/BIN`
* Windows side `sprites` goes to `REALM/BIN`
* Windows side `basic-dos33/MONSTERS.TXT` goes to `REALM/MONSTERS/MONSTERS` (remove `.TXT`)
* Windows side `basic-dos33/PLIST.TXT` is not needed

For the BASIC programs, one would need to develop a BASIC script generator similar to `DEPLOY0` etc., only modified for the ProDOS directory structure.
