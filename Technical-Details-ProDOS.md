Updating *Realm* for ProDOS
===========================

A ProDOS version of *Realm* was never contemplated until 2021.  The payoffs are as follows:

* Single 800K disk image instead of four 140K images
* No disk swapping, assuming emulated or real machine has the right kind of drive
* Room on the disk for each party to have their own maps
* Compatibility with ProDOS devices such as MicroDrive Turbo
* Use of the RAM disk on 128K systems

On a personal note, I never made the switch to ProDOS in its day.  I skipped from DOS 3.3 directly to Mac circa 1988.

Issues
======

* `HGR` and `TEXT` may cause movement of memory that doesn't happen in DOS 3.3.  To my mind, Apple's documentation is not clear about what goes on here.  So far it doesn't seem to require any changes.
* ProDOS invades main RAM all the way down to $9200 assuming one open file.  We will have to do even more swapping from disk.
* Cannot load binaries above `HIMEM`, which the DOS 3.3 version of *Realm* does frequently.

To deal with the change in memory handling, artwork and maps are swapped in and out.  Variables are moved to the highest available memory, which means maps have to move lower.

This means any hard coded map addresses have to be updated.  Unfortunately this involves the machine language terrain interpreters.

Revised Memory Map
==================

Address | Usage | Format
--------|-------|-------
$00-$06 | Used by Machine Code | Binary Data
$100-$1FF | Stack | System
$200-$2FF | Input Buffer | System
$300-$3B7 | Sound, `S2` | Machine Code
$400-$7FF | Text Screen | System
$800-$9B0 | Outdoor Sprites | Binary Data
$800-$AE8 | Town Sprites | Binary Data
$800-$FFB | Dungeon Sprites + Brushes | Binary Data
$B00-???? | Town Back Buffer | Binary Data
$801-$10FF | Large Merchant Programs | AppleSoft BASIC
$B00-$10FF | Small Merchant Programs | AppleSoft BASIC
$801-$3FFF | Character Utilities | AppleSoft BASIC
$1000-???? | Dungeon Back Buffer | Binary Data
$1000-$1504 | `CHAIN` (1) | AppleSoft BASIC
$1100-$11FF | Artwork Painter, `SDP.INTRP` | Machine Code
$1200-$136D | Calculations, `MRC3` | Machine Code
$1400-???? | Dungeon Back Buffer | Binary Data
$178E-$1FF5 | Terrain Painters (2) | Machine Code
$2000-$3FFF | Graphics Screen | Binary Data
$4000-$6CFF | Main Programs | AppleSoft BASIC
$6E00-$7A7F | Map Data(3) | Binary Data
$6D00-$7B18 | Monster Artwork (4) | Binary Data
$7C00-$91FF | BASIC Variables (5) | AppleSoft BASIC
$9200-$95FF | ProDOS file buffer (6) | System
$9600-$BFFF | `BASIC.SYSTEM` | System
$C000-$CFFF | Input/Output | System
$D000-$FFFF | Apple \]\[ ROM | System

(1) This is not Apple's `CHAIN`

(2) Largest range, `TOWN.INTRP2`

(3) Largest range, outside maps

(4) Largest picture, `HYDRA`, 3608

(5) We only set `LOMEM` and let ProDOS manage `HIMEM`

(6) ProDOS moves `HIMEM` down $400 while a file is opened

Machine Code Parameters
=======================

Map addresses hard coded into the three terrain painters must change for ProDOS.  This is done by poking in the new addresses from BASIC.  The parameter locations are found by searching for absolute page addresses `#$80` (main map), `#$83` (denizen map), `#$86` (monologues) in the CiderPress disassembly (however they cannot be replaced blindly).  There are also some `SBC` operations that calculate locations in a back buffer.  The old page offset for the `TOWN.INTRP2` back buffer is `#$78`. The old page offset for the `DNGN.INTRP` back buffer seems to be two-fold, `#$6C` and `#$70`.

Address | Decimal | Old Value | New Value | Painter
--------|---------|-----------|-----------|--------
$1977 | 6519 | $80 | $6E | `OUTSIDE.INTRP`,`TOWN.INTRP2`,`DNGN.INTRP`
$199E | 6558 | $80 | $6E | `OUTSIDE.INTRP`,`TOWN.INTRP2`,`DNGN.INTRP`
$19B1 | 6577 | $80 | $6E | `OUTSIDE.INTRP`,`TOWN.INTRP2`,`DNGN.INTRP`
$19D0 | 6608 | $80 | $6E | `OUTSIDE.INTRP`,`TOWN.INTRP2`,`DNGN.INTRP`
$1B7F | 7039 | $80 | $6E | `OUTSIDE.INTRP`,`TOWN.INTRP2`,`DNGN.INTRP`
$1BCD | 7117 | $80 | $6E | `OUTSIDE.INTRP`,`TOWN.INTRP2`,`DNGN.INTRP`
$1C3F | 7231 | $80 | $6E | `TOWN.INTRP2`
$1FE6 | 8166 | $80 | $6E | `TOWN.INTRP2`
$193C | 6460 | $83 | $71 | `TOWN.INTRP2`
$1BE1 | 7137 | $83 | $71 | `TOWN.INTRP2`
$1C1D | 7197 | $83 | $71 | `TOWN.INTRP2`
$1C96 | 7318 | $83 | $71 | `TOWN.INTRP2`
$1CAE | 7342 | $83 | $71 | `TOWN.INTRP2`
$1FDB | 8155 | $83 | $71 | `TOWN.INTRP2`
$1D43 | 7491 | $86 | $74 | `TOWN.INTRP2`
$17E5 | 6117 | $78 | $66 | `TOWN.INTRP2`
$1BDE | 7134 | $80 | $6E | `DNGN.INTRP`
$1BF6 | 7158 | $80 | $6E | `DNGN.INTRP`
$1C92 | 7314 | $80 | $6E | `DNGN.INTRP`
$1D76 | 7542 | $80 | $6E | `DNGN.INTRP`
$1DA6 | 7590 | $80 | $6E | `DNGN.INTRP`
$1E0A | 7690 | $80 | $6E | `DNGN.INTRP`
$1E3A | 7738 | $80 | $6E | `DNGN.INTRP`
$1E7D | 7805 | $80 | $6E | `DNGN.INTRP`
$1EA9 | 7849 | $80 | $6E | `DNGN.INTRP`
$1EEC | 7916 | $80 | $6E | `DNGN.INTRP`
$1F31 | 7985 | $80 | $6E | `DNGN.INTRP`
$1F4A | 8010 | $80 | $6E | `DNGN.INTRP`
$1F6A | 8042 | $80 | $6E | `DNGN.INTRP`
$1F7F | 8064 | $80 | $6E | `DNGN.INTRP`
$1CC8 | 7368 | $6C | $5A | `DNGN.INTRP`
$1FDD | 8157 | $6C | $5A | `DNGN.INTRP`
$1FE5 | 8165 | $70 | $5E | `DNGN.INTRP`
