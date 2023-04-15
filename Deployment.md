Deployment
==========

If you want to play *Realm*, please see [Installation](https://github.com/dfgordon/Realm/wiki/Installation).  If you are interested in modifying the code, read on.

Build vs. Deploy
----------------

The term "deploy" is intended as a subset of "build."  Historically "building" had little meaning since there was no source (machine code was by hand).  The modern project introduced assembly source, however at present we do not cross-assemble.  The assembly is done on an emulator *before deployment*.  Tokenization of BASIC is handled *during* deployment by `a2kit`.

Preliminaries
-------------

Start by cloning the *Realm* repository.  Next install [a2kit](https://github.com/dfgordon/a2kit).  If you have the [rust toolchain](https://rust-lang.github.io/rustup/index.html), you can simply type `cargo install a2kit`, which should work on a wide variety of platforms.  You can also download an executable from the [release page](https://github.com/dfgordon/a2kit/releases).  If you use `cargo`, the path is taken care of automatically, otherwise don't forget to put `a2kit` where the shell can find it.

Deploy Full Release
-------------------

The full release script will create a directory with the following contents

* DOS 3.3 master, dungeon, monster, and setup disks in WOZ format
* ProDOS 800K disk in WOZ format
* ProDOS 800K disk in PO format
* HD Installer disks 1 to 3 in WOZ format

To run the script, navigate to the `scripts` directory in the *Realm* project directory. Type

```sh
python deploy-release.py <x.x.x> <proj_path> <distro_path>
```

Replace `<x.x.x>` with the version (this only affects the directory name).  For `<proj_path>` you will presumably have `..` (parent).  The `<distro_path>` is where the `Realm-vxxx` directory will be created.  If it already exists you are prompted to overwrite.

Targeted Release
----------------

The `deploy-release.py` script is a wrapper for three other scripts: `deploy-installer.py`, `deploy-dos33.py`, and `deploy-prodos.py`.  Any of these can be run independently to produce a subset of the disk images.  The command line arguments are the same for all three:

```sh
python deploy-<target>.py <img_type> <proj_path> <distro_path>
```

The `<img_type>` can be `woz`, `do`, or `po`.  The `<proj_path>` is the same as above.  The `<distro_path>` is *not* the same as above, in particular, an enclosing directory is *not* created, and there is no check against overwriting.

Gotchas
-------

* The scripts assume that `a2kit` is in the path.  This should automatically be the case if you install it with `cargo`.

* Remember this is not a full build, in particular:

    * If assembly sources change they have to be reassembled, the script only copies the binaries.
    * If you are editing `text.json` in order to change monologues or troves, don't forget to run `realm-map-writer.py` to write the changes back to the native binaries.  This presupposes that the full set of JSON files have been created using `realm-map-reader.py`.
