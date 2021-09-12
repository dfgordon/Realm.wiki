Known Issues
============

Ships
-----

The way the party's ships are saved is not ideal.  In the DOS 3.3 version, when one party acquires or moves a ship, the same happens for all parties (because they all share the same maps).  In either version, the location of ships is updated automatically when entering any map point.  This can create an unexpected (yet helpful) circumstance if the party dies inside the map point, since the party's other data is not automatically saved.

The map update inconsistency could be fixed by using temporary map files when entering a map point.  The problem is on DOS 3.3 we prefer to reserve disk space for expansion of program files.

High Priest
-----------

In all versions prior to 1.4.0, it is possible to encounter High Priest Zaris in the Cave of Horror.  Apart from a serious disruption in the storyline, this creates the problem that at the end of the interaction the party is teleported to a point inside the dungeon walls.  The party is still shown in the square with Zaris, but the blocked movement sound is played.  Pressing the correct direction key will allow the party to escape being trapped in the dungeon wall.

This is fixed in v1.4.0.

Diagonal Movement Issues
------------------------

Various map features were designed under the assumption that diagonal movement would not be allowed.  As a result, allowing diagonal movement causes certain obstacles built into the maps to become ineffective.  I decided to tolerate this in exchange for a better experience in evading guards and monsters.  Note that the issue with the high priest was a consequence of this issue.
