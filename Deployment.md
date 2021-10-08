Deployment
==========

If you want to play *Realm*, please see [Installation](https://github.com/dfgordon/Realm/wiki/Installation).  If you are interested in modifying the code, read on.

Build vs. Deploy
----------------

The term "deploy" is intended as a subset of "build."  The reason for this distinction is that, historically, the binaries needed by *Realm* were directly created "by hand." Even the machine language op-codes and addresses were directly entered at the keyboard.  As a result, "building from source" had no meaning.  To prepare a distribution was just a matter of copying files.  Today this is replaced, in concept, by copying files to disk images, possibly with a tokenization step.

Given the above, we tend to regard the binaries as fundamental.  The machine code, artwork files, sprites, and map files, are pre-built into the project tree, and originate from the vintage or emulated computer system.

Nowadays it might be possible to create something resembling a modern build.  Assembly language sources could (perhaps) be assembled on the modern computer.  The `json` form of the map files could be regarded as fundamental (even though the binaries predate the invention of `json`).  Something similar could be done with the other binaries.

Preliminaries
-------------

Start by cloning the *Realm* repository into `~/Documents/appleii/`.  If you want to use a different project path, do a multi-file search for `Documents` to find all the hard coded paths that need to be changed.  You only need to edit files in the `scripts` directory.

Next install `Virtual ][` on the Macintosh and follow the guidance in the documentation to set up your `disk folder`.  Deployment from Windows is possible, but not recommended (see below).

DOS 3.3 Deployment Workflow
---------------------------

This is the workflow for deployment to four 5.25 inch floppy disks, using DOS 3.3.  This requires `Virtual ][` on Macintosh.

1. If this is the first deployment, or if you want to start from scratch, copy the following disk images from `Realm/disk-images` to the `disk folder`:
    * `realm-dos33-master.DO`
    * `realm-dos33-dungeon.DO`
    * `realm-dos33-monster.DO`
    * `realm-dos33-setup.DO`
    * `DOS33 Master.DO`
2. Verify the `realm_path` variable in `deploy-all-dos33.scpt`.
3. Run the `deploy-all-dos33.scpt` script.  You may want to copy it into the `Virtual ][` user scripts folder for easy access.  This reads all files from the Mac, enters them line by line into the virtual machine, and saves them onto the appropriate deployment disk images.  A dialog allows you to choose which elements to deploy.
    * A full deployment takes 10-15 minutes on my Mac mini (2014)
    * For a fresh deployment, select everything except `clean first`
    * Selecting `init/clean for distribution` will delete any parties, so if your party data is important, export it before doing this.

ProDOS Deployment Workflow
--------------------------

This is the workflow for deployment to a 3.5", 800K bootable floppy disk.  This requires `Virtual ][` on the Macintosh.

As a historical note, the very last model in the line, the Apple //c plus, was the only model that supported 3.5", 800K floppies out of the box.

1. If this is the first deployment, or if you want to start from scratch, copy the following disk images from `Realm/disk-images` to the `disk folder`:
    * `realm-prodos.po`
    * `prodos-basic.po`
2. Create a `Virtual ][` configuration with an `OmniDrive` and a `DISK ][`, call it `omni.vii`, and put it in the `disk folder`.  You only need to do this once.
3. Verify the `realm_path` variable in `deploy-all-prodos.scpt`.
4. Run the `deploy-all-prodos.scpt` script.  You may want to copy it into the `Virtual ][` user scripts folder for easy access.  This works the same as the DOS 3.3 version, only it is a bit simpler since there is no duplication across multiple disks.

Gotchas
-------

* If you are editing `text.json` in order to change monologues or troves, don't forget to run `realm-map-writer.py` to write the changes back to the native binaries.  This presupposes that the full set of JSON files have been created using `realm-map-reader.py`.
* Python scripts use `pathlib`, so searching for POSIX style paths like `Documents/appleii` will not succeed in general.
* At present there seems to be an issue with `Virtual ][` where invoking the deploy scripts directly from the scripts menu does not actually start the script.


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
