Known Issues
============

(May contain minor spoilers)

Ships
-----

In the DOS 3.3 version, when one party acquires or moves a ship, the same happens for all parties (because they all share the same maps).  In either version, the location of ships is updated automatically when entering any map point.  This can create an unexpected circumstance if the party dies inside the map point, since the party's other data is not automatically saved.

Temporary map files, tables of ship coordinates, or auto-saving everything, are possible solutions.

Diagonal Movement Issues
------------------------

Various map features were designed under the assumption that diagonal movement would not be allowed.  As a result, allowing diagonal movement causes certain obstacles built into the maps to become ineffective.  I decided to tolerate this in exchange for a better experience in evading guards and monsters.

A possible "fix" would be to block diagonal movement if it would not also be possible in two steps.  This would make `MAP.INTRP` a little longer, possibly requiring trimming elsewhere.

Old Versions
============

Baron
-----

In all versions prior to 1.4.0, refusing the Baron's offer to review the plan doesn't work, and irreversibly grows the stack.

This is fixed in v1.4.0.

High Priest
-----------

In all versions prior to 1.4.0, it is possible to encounter High Priest Zaris in the Cave of Horror.  Apart from a serious disruption in the storyline, this creates the problem that at the end of the interaction the party is teleported to a point inside the dungeon walls.  The party is still shown in the square with Zaris, but the blocked movement sound is played.  Pressing the correct direction key will allow the party to escape being trapped in the dungeon wall.

This is fixed in v1.4.0.

Keyboard Layouts
----------------

The Apple \]\[ plus keyboard layout differs from the Apple //e, and most modern keyboards.  In versions prior to 1.4.0, movement on a real Apple \]\[ plus keyboard is awkward at best.

This is improved in v1.4.0 with additional movement keys optimized for the Apple \]\[ plus keyboard layout (based on photos).

Swimmers
--------

Denizens in the water are usually meant to represent statues, but there are some live denizens in the water.  Prior to v1.4.0, strange results could ensue when attacking a swimmer, or exiting a ship in their square.

This is fixed in v1.4.0 (incidentally, attacking a statue will turn denizens hostile).
