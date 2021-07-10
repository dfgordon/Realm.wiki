Technical Details of *Realm*
============================

This document deals with the game from a programmer's perspective.  If anyone is interested in playing the game, this may contain minor spoilers.

Memory Management
=================

*Realm* requires 48K of RAM and `DOS 3.3`.  The high level program is AppleSoft BASIC, but calls to directly coded machine language are used when performance is crucial.  Memory management is often explicit.  Memory usage is extremely tight, and programs have to be frequently swapped in and out from disk.

Memory Map
----------

The upper 16K of the Apple \]\[ address space is occupied by I/O and ROM, leaving the lower 48K for RAM. Additional RAM can only be accessed via bank switching, which *Realm* does not do (the ProDOS version can use a RAM disk, however). The memory map for an Apple \]\[ running *Realm* is shown in the table below.  Note especially that BASIC programs are loaded at a few different locations.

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
$B01-$10FF | Small Merchant Programs | AppleSoft BASIC
$801-$3FFF | Character Utilities | AppleSoft BASIC
$1000-???? | Dungeon Back Buffer | Binary Data
$1000-$1504 | `CHAIN`(1) | AppleSoft BASIC
$1100-$11FF | Artwork Painter, `SDP.INTRP` | Machine Code
$1200-$136D | Calculations, `MRC3` | Machine Code
$1400-???? | Dungeon Back Buffer | Binary Data
$178E-$1FF5 | Terrain Painters(2) | Machine Code
$2000-$3FFF | Graphics Screen | Binary Data
$4000-$6CFF | Main Programs | AppleSoft BASIC
$6D00-$7FFF | BASIC Variables(3) | AppleSoft BASIC
$8000-$8C7F | Map Data(4) | Binary Data
$8C80-$9A98 | Monster Artwork(5) | Binary Data
$9AA5-$BFFF | `DOS 3.3`(6) | System
$C000-$CFFF | Input/Output | System
$D000-$FFFF | Apple \]\[ ROM | System

(1) This is not Apple's `CHAIN`

(2) Largest range, `TOWN.INTRP2`

(3) This is set using `LOMEM` and `HIMEM`

(4) Largest range, outside maps

(5) Largest range, `HYDRA`

(6) *Realm* sets `MAXFILES=1`, thereby gaining a little memory back from `DOS`

Chaining and Relocating BASIC Programs
--------------------------------------

A means of moving BASIC programs around in memory during program execution allows disjoint regions of memory to be utilized.  The main use of this is to swap machine code with merchant programs.  This avoids the need to reload the entire `TOWN` program every time the user makes a purchase (which would be very slow on vintage hardware).

The Applesoft interpreter uses little-endian addresses stored in zero page to find the start and end of a BASIC program.  The start of the program is stored at location 103, and the end of the program is stored at location 175.  The interpreter does not seem to need the end of the program to run it, but it is definitely needed when editing or saving.  In order to chain one program into another (load a new program that remembers the variables from the old one), we load a binary file that contains a BASIC program, and spoof the interpreter into branching to the new program:

    100 BLOAD NEXTPROGRAM,A$4001: REM LOAD PROGRAM AT ADDRESS $4001
    110 POKE 16384,0: POKE 103,1: POKE 104,64: GOTO 110

Note line `110` is not an infinite loop, it branches to a different line `110` from another program.  Always follow the `POKE` commands with `GOTO`, on the same line.  Do not overwrite the old program's memory with the new one.

To save a BASIC program as a binary file, first get the starting address using `PEEK(103)` and `PEEK(104)`.  Get the ending address from `PEEK(175)` and `PEEK(176)`.  Calculate the length by subtracting the start from the end and type `BSAVE MYPROGRAM,A$XXXX,L$YYYY`, where `XXXX` and `YYYY` are the hex starting address and length, respectively.  The project includes deployment scripts to do this automatically.

Variables
---------

In AppleSoft BASIC, variables are scoped by program.  Apple provided the `CHAIN` program to hand off variables to a new program.  Rather than use Apple's `CHAIN`, *Realm* relies on the code relocation strategy discussed above, which also happens to preserve variables (but see note on strings below).

An important consequence of this is that all variables are essentially global.  Scoping is entirely dependent on programmer discipline.  To make things more difficult, only the the first two letters of a variable name are significant in AppleSoft.

Identifier (1)|Purpose|Indexing|Scope
----------|-------|--------|------
AA%|Auto Attack||COMBAT
AB%(4)|Hit Points|Character|global
AC%(4)|Max Hit Points|Character|global
AD%|Gold||global
AE|Food||global
AF%(4)|Strength|Character|global
AG%(4)|Intelligence|Character|global
AH%(4)|Wisdom|Character|global
AI%(4)|Agility|Character|global
AJ%(4)|Stamina|Character|global
AK%(4)|Charisma|Character|global
AP$(4,8)|Items|Character,Item|global
AX$(4,16)|Spells|Character,Spell|global
CL$(4)|Class|Character|global
DV$(4)|Armor Ready|Character|global
DW$(4)|Weapon Ready|Character|global
DX$(4)|Spell Ready|Character|global
D|Disk Number||local
FG%(6)|Flags (2)|Story Elements|global
FL%|Mode of Travel||global
FO%|Mode of Travel on Entry||global
FS%|Fast Status Mode||global
GA|Hit Die|Monster|COMBAT
GB|Damage|Monster|COMBAT
GC$|Special Attack|Monster|COMBAT
GD$|Element Type (3)|Monster|COMBAT
GE|To Hit|Monster|COMBAT
GF|Spell Damage|Monster|COMBAT
GH|Spell Area of Effect|Monster|COMBAT
GI$|Spell Name|Monster|COMBAT
GK$|Plural Suffix|Monster|COMBAT
GM|Number|Monster|COMBAT
GN(*)|Hit Points|Monster|COMBAT
GO$|Name|Monster|COMBAT
GP%(4)|Front Lines|Character|COMBAT
GS|Being Attacked||COMBAT
MA|Multiple Attack Counter||COMBAT
MD%|Map Dirty||OUTSIDE,CHAIN
NA$|Party Name||global
NM$(4)|Name|Character|global
PC%(4)|Paralysis|Character|COMBAT
PG$|Program to Chain||local
PM%(10)|Paralysis|Monster|COMBAT
PN$(10)|Saved Parties||CHARACTER
RA$(4)|Race|Character|global
RD$|RAM Disk Path||global
RM$|Realm||global
SC$|Spell Type||COMBAT
SD$|Spell Verb||COMBAT
SE$|Spell Element||COMBAT
WA|Weapon Damage||COMBAT
WB|Weapon Hit||COMBAT
WD%(4)|Drive Mappings|Disk|global
WR|Weapon Range||COMBAT
WS%(4)|Slot Mappings|Disk|global
WT%(4)|Max Level|Character|global
WT%|Denizen Code||COMBAT,DUNGEON,TOWN
WU(4)|Hit modifier|character|global
WV%(4)|Volume Mappings|Disk|global
WX%|Safe Dungeon Level (4)||DUNGEON
WX%|Town Hostile||TOWN
WY%|Dungeon Level||DUNGEON
WY%|Ship Owner||TOWN
X,Y|Outside Coordinates||global
XT,YT|Inside Coordinates||DUNGEON/TOWN
ZA%(4)|Experience|Character|global

(1) Array dimensions are given as the number elements.

(2)  0=Fonkrakis, 1=Abyss, 2=Wornoth, 3=enlightened, 4=power of light, 5=ethereal

(3) F=fire, I=ice, L=lightning, R=radiation, U=undead, M=psychic, P=poison, A=acid

(4) Above this level monsters flee, below it they attack.

AppleSoft Strings
-----------------

There are various well known bugs in AppleSoft.  One issue is that strings can become corrupted.  To save storage, string variables share common data (e.g., if two strings are the same).  When space runs out a garbage collector tries to dispose of unreferenced data.  Unfortunately this process is buggy.  The workaround is to invoke the garbage collector *before* space runs out.  The strategy employed in *Realm* is to run `FRE(0)` when swapping programs, and before intensive string operations.

Another issue is that the *Realm* chaining system does not preserve string literals.  When assigning a string that needs to be persistent, we use seemingly extraneous expressions, e.g., `RM$ = "ARR"+"INEA"`, or `AP$(A,L) = LEFT$(A$+" ",LEN(A$))`, to force the interpreter to copy the string.  The following regular expression is useful when using a modern editor to find all AppleSoft string assignments:

`[0-9:]\s+\w+\$\s*(\(.+\))?\s+\=`

Binary Data (Retired)
------------------------

In the original code, some binary flags were used in place of ordinary variables.  The 5 flags starting at $6CF0 were saved in the file `CK:PARTYNAME`.

I decided to do away with this and put these in ordinary integer variables, so these are now replaced with `FL%` and `FG%(0)` through `FG%(5)`.

Address | Decimal | Value | Meaning
--------|---------|------|------
$1FFB | 8187 | 0 | walking
| | 16 | sailing
| | 32 | flying
$6CF0 | 27888 | 0 | pyramid 1 not entered
| | 8 | key 1 used
| | 16 | prism 1 used
$6CF1 | 27889 | 0 | pyramid 2 not entered
| | 8 | key 2 used
| | 16 | prism 2 used
$6CF2 | 27890 | 0 | pyramid 3 not entered
| | 8 | key 3 used
| | 16 | prism 3 used
$6CF3 | 27891 | binary | enlightened
$6CF4 | 27892 | binary | power of light
$6CF5 | 27893 | binary | altar 1
$6CF6 | 27894 | binary | altar 2
$6CF7 | 27895 | binary | altar 3

Sprites and Shapes
==================

Terrain maps are drawn using 14x12 bitmap sprites, similar to [*SDP*](https://github.com/dfgordon/SDP) fast shapes.  In the Apple II high resolution screen buffer, a byte of memory is organized as seven binary pixels, packed horizontally, plus a color bit. Color is determined by the color bit along with details of pixel placement.  The whole sprite takes 24 bytes.  The pixels are stored as two columns of bytes, first the left 7x12 set of pixels, followed by the right 7x12 set of pixels.

Sprites are found packed in three files, `OUTSPS` (outside terrain), `TWNSPS` (town terrain and denizens), and `DNGNSPS` (dungeon terrain).  There is no header or metadata, the sprites are simply packed in order of ascending terrain code (0-15). In `OUTSPS` this is followed by two sprites for representing the party, one for flying, one for walking.  In `TWNSPS`, there is a only a sprite for a walking party, followed by sprites for 14 town denizens.  In `DNGNSPS` the walking party is sprite 17.  For some reason there is a townsman as sprite 16.

Monster artwork is drawn using basic lines, plus a standard Apple II shape table.  The shape table is the basic brush set `D0` in *SDP*.  In Realm, the `D0` data is actually embedded in `DNGNSPS`, at offset $200.


Machine Language Routines
=========================

These machine language programs were hand coded using the Apple Monitor ROM.  These codes are convoluted, due to the fact that repeatedly patching a program using the Monitor tends to result in a wild pattern of branches and jumps.

These programs are allowed to use gaps between blocks of instructions as local variable storage.  In other words, the program that is stored on disk actually has both instruction regions and data regions.  More generally, they tend to use any free space between $800 and $1FFF for variables.  The few bytes at the high end of this region are used most often.  Most of the programs also use $00-$06, which it should be noted overlaps with AppleSoft `JMP` continuation.

These programs are self-editing.  In particular, they manipulate `LDA` and `STA` operands.  I have noted at least one case where `JMP` operands are also manipulated.  So the static picture of the code as seen in an editor has to be interpreted with care.

Due to these complexities I will probably never fully recover the inner workings of these programs.  What is fairly easy to recover are the entry points, inputs and outputs, and rough pseudocode.

Program `S2`
------------

Address space: $300-$3B7

This is the code that produces the sounds.  It also contains the stack repair program from the AppleSoft BASIC reference manual.  It is not relocatable.

These read and write to a few bytes of storage just below high resolution graphics page 1, in particular, $1FFD, $1FFE, and $1FFF (8189,8190,8191).

Address | Decimal | Subroutine | Parameters
--------|---------|------------|------------
$0300 | 768 | Up Chirp | 769,813
$033D | 829 | Down Chirp | 830,881,886
$037D | 893 | Single Bootfall
$0390 | 912 | Oops Noise | $1FFF/8191=50
$0399 | 921 | Pulse Speaker
$039D | 925 | Double Bootfall
$03AA | 938 | Stack Fixer

The graphics interpreter `SDP.INTRP` uses locations $0300-$0303 for a callback.  As a result, whenever *Realm* calls `SDP.INTRP`, data is swapped in and out of locations $0300-$0303 before and after.

Program `MRC3`
--------------

Address space: $1200-$136D

This is called from the terrain intepreters `DNGN.INTRP`, `TOWN.INTRP2`, and `OUTSIDE.INTRP`.  This is not called directly from BASIC. Perhaps this was an acronym for "Mordock's Realm Calculations."  The subroutine at $1342 appears to be no more than multiplying two bytes and putting the product in a word.

Address | Decimal | Subroutine | Parameters
--------|---------|------------|------------
$1200 | 4608 | Map row to screen address | in: $1BFF=1-9
||| out: $13DE,$13DF=screen address
$1342 | 4930 | Get sprite address | in: $00,$01=sprite size,sprite code
||| out: $02,$03=offset to sprite

Program `OUTSIDE.INTRP`
----------------------

Address space: $18F0-1BDF

The outside interpreter is the simplest, all it has to do is paint the screen and allow or block movement.  There are no monsters, denizens, troves, or monologues.

Address | Decimal | Subroutine | Parameters
--------|---------|------------|------------
$18F0 | 6384 | Display Terrain | in: $1FFB=walk(0), sail($10), fly($20)
||| in: $1FFC,$1FFD=map address
||| in: $1FFE,$1FFF=X/2,Y
||| out: $1FFA=moved(0), blocked($10)
$1955 | | part of main, paint screen
$1A24 | | LDA terrain code, map aligned to page |
$1BA4 | 7076 | Get Terrain | in: $1FFE,$1FFF=X/2,Y
||| in: $1FFC,$1FFD=map address
||| in: $1FF9=is X odd
||| out: $0300=terrain code

Notes:
* Map address is hard coded, but still must be input
* Start of sprites hard coded as $800
* Remember there are two columns per byte in the map
* Locations $18FF and $1903 both hold the ether terrain code.  To block flight over mountains (e.g. in the Abyss) we can replace one of these with the mountain code.  The Astral spell can put any value greater than 15 in both places to allow ethereal travel.

Rough pseudocode for call 6384:
* load terrain code, if blocked exit
* Decrement X and Y by 4
* Set columns/2 and rows, $1BFE=#$05, $1BFF=#$09
* Move $04, $05 to $13E0, $13E2 - unnecessary?
* Loop on $1BFF
* MRC3.$1200 (put screen address in $13DE,$13DF, using row stored in $1BFF)
* Loop on $1BFE
* Sprite size to $00, Terrain code to $01
* MRC3.$1342 (store sprite offset in $02,$03)
* Paint sprite onto screen

Program `DNGN.INTRP`
----------------------

Address space: $1868-$1FED

This interprets the dungeon map and paints the dungeon environment. It handles adjusting the map so that monsters either flee from the party or move toward them.  It finds the index to the treasure trove guarded by a special monster.

Address | Decimal | Subroutine | Parameters
--------|---------|------------|------------
$18F0 | 6384 | Display Terrain | in: $1FFB=monsters aggressive(0),fearful($10)
||| in: $1FF9=is X odd
||| in: $04,$05 = ?
$1A24 | | LDA terrain code, map aligned to page |
$1BA4 | 7076 | Get Terrain | in: $1FFE,$1FFF=X/2,Y
$1BD8 | 7128 | Find Trove | in: $1FFA,$1FFB=current X/2,Y
||| in: $1FFE,$1FFF=start search at X/2,Y
||| in: $1FF9=is X odd
||| in/out: $04=index to trove, init to 0
||| in/out: $05=completion flag, init to 0

Notes:
* Must set `MRC3` $1202 to $1C, because vertical index is $1CFF instead of $1BFF.
* There may be a bug where fleeing monsters sometimes disappear near edges of the map.  I can recall trying to figure this out in the retro-era, but at this point choose to regard it as part of the game.

Program `TOWN.INTRP2`
----------------------

Address space: $178E-$1FF5

This interprets the town map and the town denizens map and paints the town environment.  It handles causing the guards to pursue a party that runs afoul of the law.  It finds the monologue of a special denizen.

It appears this routine makes use of a back buffer of the map at location $0B00, in connection with hostile guards.  I don't remember why this was done.

Address | Decimal | Subroutine | Parameters
--------|---------|------------|------------
$17D8 | | get back buffer address | in: $1FFC,$1FFD=main address
||| out: $1AFD,$1AFE=backing address
$1900 | 6400 | Display Terrain | in: $1FFE,$1FFF=X/2,Y
||| in: $1FF9=is X odd
||| in: $1FFC,$1FFD=map address
||| in: $1FFB=walking (0) or sailing ($10)
||| in: $1FF7=peaceful (0) or hostile ($10)
||| out: $1FFA=moved(0) or blocked($10)
$1A24 | | LDA terrain code, map aligned to page |
$1AF8 | | load sprite byte | in: $1AF9,$1AFA
$1AFC | | paint screen | in: $1AFD,$1AFE=screen address
$1BA4 | 7076 | Get Terrain | in: $1FFE,$1FFF=X/2,Y
||| in: $1FFC,$1FFD=map address
||| in: $1FF9=is X odd
||| out: $0300=terrain code
$1BAD | | Out of bounds handler | out: LDA terrain
$1C90 | 7312 | Find Monologue | in : $1FFE,$1FFF=start search at X/2,Y
||| in : $1FFA,$1FFB=current X/2,Y
||| in: $1FFC,$1FFD=map address
||| in: $1FF9=is X odd
||| in/out: $04=index to monologue, init to 0
||| in/out: $05=completion flag, init to 0
$1D23 | 7459 | Display Monologue | in : $04=index to monologue
||| note: map address appears hard coded
$1D69 | | LDA terrain code, arbitrary map address | in: $1FF9=is X odd
||| in: $1FFC,$1FFD=map address
||| in: $1FFE,$1FFF=X/2,Y
$1FD5 | | Set map address $8352 |
$1FE0 | | Set map address $8000 |

Notes:
* Map address is hard coded, but still must be input
* Start of sprites hard coded as $800
* Remember there are two columns per byte in the map

Rough pseudocode for call 6400:
* load terrain code, if blocked exit
* load people code, if blocked exit
* check hostility, if yes branch elsewhere
* Decrement X and Y by 4
* Set columns/2 and rows, $1BFE=#$05, $1BFF=#$09
* Loop on $1BFF
* MRC3.$1200 (put screen address in $13DE,$13DF, using row stored in $1BFF)
* Loop on $1BFE
* MRC3.$1342 (store sprite offset in $02,$03)
* Paint sprite onto screen

Program `SDP.INTRP`
-------------------

Address space: $4B00-$4BFE

This is `SDP.INTRP.E` from *SDP*, only loaded at $1100 (4352).  This renders a squeezed *SDP* picture loaded at $8C80.  There are subroutines in `OUTSIDE` and `DUNGEON` that set up the callback at $0300 with the picture address, and restore the sound program `S2`, which overlaps the same memory.  This is not needed in `TOWN` since the frame does not change upon entering or leaving.

Realm Terrain
==============

There are three basic types of terrain: outside, town, and dungeon.  However, in a town, there is actually a fourth type of "terrain" used to display the town denizens.  In particular, every grid point in the town has a corresponding grid point for the denizens (doubling the storage requirement).

Terrain is saved as a nibble (every bit is precious).  The encoding is as follows:

Code|Town|Denizen|Outside|Dungeon
----|----|------|-------|-------
0|Food|Guard|Pyramid|Stairs Up
1|Tree|Human|Forest|Stairs Down
2|Pub|Elf|Mountain|Earth
3|Shipyard|Dwarf|Swamp|Corpse
4|Water|Hobbit|Water|Water
5|Wall|Adventurer|Ether|Stalagtites
6|Table|Wizard|Lava|Table
7|Library|Marine|Castle|Floor
8|Temple|Dragon|Volcano|Door
9|Weapons|Special Human|Dormant Volcano|Lava
10|Door|Special Elf|Door|Chest
11|Warship|Special Dwarf|Warship|Mordock
12|Fire|Special Hobbit|Iron Tower|Trap
13|Road|Special Dragon|Dungeon|Special Monster
14|Armour|Corpse|Town|High Priest
15|Field|Nil|Field|Monster

Format of Map Files
===================

All map files are loaded at location $8000 (32768). Each type of map consists of a packed sequence of nibbles which indicate the type of terrain located at a given grid point.  The nibbles are arranged like a FORTRAN array, where the first index runs East, the second index runs South, and the third index runs down into the ground if you happen to be in a dungeon.  The size of each type of map is as follows:

Type | Size
-----|-----
Outside | 80 x 80
Town | 40 x 40
Dungeon | 20 x 20 x 8*

\* Interpretation of dungeon levels is subtle, see below.

Outside
--------

The outside map files, `ARRINEA`, `FONKRAKIS`, `ABYSS`, and `WORNOTH`, consist simply of an 80 x 80 map. The maps change if any party acquires a ship, i.e., all parties share each other's ships. Maps are auto-saved upon entering a town or dungeon, while other party data is never auto-saved (this can lead to an inconsistency, but it is tolerable).

***
In the recovery state, each party had its own map of `ARRINEA`, and its own ships, but on the other hand, the game could not be saved in any other realm.  In the ProDOS version, each party has its own map of every realm, thanks to ample disk space.
***

Town
----

The town map consists of a 40 x 40 terrain map, a 40 x 40 people map, the town name, and monologues attached to certain town inhabitants.  In particular,

Address|Data|Length
-------|----|------
32768-33567|Terrain Map|L=800
33568-33617|Name|L=50
33618-34417|People Map|L=800
34418-35257|Monologues|L=120x7

There are seven monologues each occupying 120 bytes.  They are associated with people codes 9-14 (“specials”) according to the order in which they appear in memory.  Thus, there should be no more than seven specials in a town.  The special must be replaced by a corpse if killed.  Adding, moving, or deleting corpses outside of this construct will break the monologue system.

Some monologues start with a control character.  This indicates that the monologue triggers a dialog subroutine.  The control codes are:

Control Character | Story Element | Realm
------------------|-----------------|------
1/ctrl-A|Sage|Arrinea
2/ctrl-B|Bakro|Arrinea
5/ctrl-E|Archwizard|Arrinea
6/ctrl-F|Alchemist|Any
9/ctrl-I|Red prism|Fonkrakis
12/ctrl-L|Baron X|Fonkrakis
14/ctrl-N|Clear prism|Arrinea
15/ctrl-O|Prodigy|Arrinea
16/ctrl-P|Gaurdian|Wornoth
18/ctrl-R|Gatemaster|Wornoth

Dungeon
-------

The dungeon map consists of a 20 x 20 x 8 map, the dungeon name, and a list of treasure.  The dungeon levels are not strictly limited to the nominal 20 x 20 rectangle, however.  The dungeon interpreter views the dungeon as a single 160 x 20 (rows x columns) level, in which the function of a ladder is to teleport the adventurer by 20 rows, either north or south.  The dungeon walls prevent the adventurer from simply walking between levels.  Although it is not exploited much, this system allows for a complex level topography.  It does require, however, limiting the user's view of the map, in order to maintain the illusion.

Address | Data | Length
--------|------|-------
32768-34367|Map|L=1600
34368-34767|Treasure|L=80x5
34768-34797|Name|L=30

There are five treasure troves each occupying 80 bytes.  Each treasure is a text description of several items separated by slashes.  For example,

`DAGGER/WAND OF FIRE/LIGHTNING ROD.`

Each treasure trove is associated with terrain code 13, “special monster”.  After a special monster is killed, it must be replaced by the corpse terrain code.

Realm Geography
===============

There are four Realms: Arrinea, Fonkrakis, Wornoth, and Abyss.  Travel between realms takes place at Pyramid Gates.  To get inside a Pyramid Gate requires a special key, and travel through the gate is only possible with a special prism.  The location of towns, castles, and dungeons, is as follows:

Arrinea
------------
Name|Type|Coordinates
----|-----|-----------
towne hobulus|Town|13,67
the city of ophenius|Town|45,15
towne vodarc|Town|24,36
towne pleusoria|Town|34,35
towne sondor|Town|16,46
towne embius|Town|45,27
towne moxalia|Town|69,57
port simboria|Town|30,65
towne amoria|Town|61,29
towne raelton|Town|38,70
tylvon harbour|Town|42,9
towne kossarc|Town|21,26
towne lodossia|Town|60,50
the city of hethor|Town|9,40
the city of mirrifius|Town|63,12
enlightenment|Town|8,21
castle trueblood|Castle|19,32
castle lemphocym|Castle|71,35
castle blackmoore|Castle|45,8
castle nofpheaus|Castle|34,69
the haunted chasm|Dungeon|31,34
the gateway to death|Dungeon|31,13
the dungeon of darkness|Dungeon|51,18
the well of shadow|Dungeon|43,38
the dungeon of nihm|Dungeon|29,49
the dungeon of sedrik|Dungeon|22,58
the devil's hole|Dungeon|49,72
the cave of horror|Dungeon|47,52
the pits of peril|Dungeon|66,29
the hellish inferno|Volcano|71,21

Fonkrakis
------------
Name|Type|Coordinates
----|-----|-----------
towne ghemalia|Town|14,35
castle modrosia|Castle|41,2
the black fortress|Castle|36,48
the wicked pit|Dungeon|20,31

Wornoth
-------
Name|Type|Coordinates
----|-----|-----------
Hellport|Town|24,22
Damnation Docks|Town|33,48
Inferno City|Town|4,3
Iron Tower|Castle|39,34
Forsaken Mine|Dungeon|74,5
Dungeon of Mordock|Dungeon|39,34

Abyss
------------
Name|Type|Coordinates
----|-----|-----------
Sulphur City|Town|56,34
Famine Ridge|Town|15,50
Vermin Village|Town|26,64
Brimstone Bay|Town|11,24
The Depths of Doom|Dungeon|32,0
The Condemned Caverns|Dungeon|42,39
