2017.02.14 14.24 HEAVILY DEPRECATED - PLEASE REWRITE

Bash's code is split into a jumble of oddly-named source files.
This page should help you figure out what's where (originally by
Lojack [here](http://forums.bethsoft.com/topic/1399559-relz-wrye-bash/page-2#entry21320560)).
Needs more work - as refactoring freezes please add remaining new modules and
document down to the level of important classes

###Core Bash

Those modules should all be packages (some already split). They define the data model,
the GUI and the patchers.

#### balt.py
Common UI classes and other wx-wrapper classes. Examples are the hSizer,
vSizer functions, which provide shorthand ways to define sizers and
layouts. Other stuff like the askXXX() functions. Most of these are 
thin-wrappers that just provide better default arguments, etc, although
there are a few hard hitters, most notably `UIList` the base class of
the GUI lists and the Link class hierarchies, defining menu items. UIList
took the place of Tank (relics of which are still in balt) and basher.List
(not around anymore). The goal is to make this into another package which
completely wraps the graphics library, so the rest of Bash code knows
nothing about it.

#### basher
Used to be a single file with pretty much all UI classes, user actions
(menu commands, etc), default settings etc. Now it is a package - its
current layout is :

```
__init.py__       : ex basher.py core, must be further split
constants.py      : constants, will grow
*_links.py        : menus and buttons (app_buttons.py)
links.py          : the initialization functions for menus, defines menu order
dialogs.py        : subclasses of balt.Dialog (except patcher dialog)
frames.py         : subclasses of wx.Frame (except BashFrame)
gui_patchers.py   : the gui patcher classes used by the patcher dialog
patcher_dialog.py : the patcher dialog
```
__Never__ import from this package.

#### bolt.py
Common functions and classes that are non-UI/wx related. Tons of utility
classes in here - Path, GPath, BinaryFile, unicode functions, CsvReader,
OmodFile, etc, etc. Could (read should) be split fairly easily into submodules.

#### bosh.py
The data model. Data sources for Bash's UILists.
BAIN code. Most of the nity-gritty details of Save file and non-patcher
modfile manipulations. A bit of initialization code (settings dictionary,
directories setup - bosh.dirs), ini parser, etc, etc. Some of the modfile
reading/writing code is still here as well. Definitely needs some love.
Used to also contain PBash and CBash patchers - those are now into the

#### patchers package

[WIP](https://github.com/wrye-bash/wrye-bash/issues/124)

#### cint.py
CBash Python interface. Defines Python classes as wrappers around the CBash API. It's very hard to read, because it's been written in syntax to maximize performance everywhere possible, using statements like:

`self.formID = FormID.EmptyFormID() if master is None else master.formID if isinstance(master, FormID) else FormID.RawFormID(master) if objectID is None else FormID.UnvalidatedFormID(GPath(master), objectID) if isinstance(master, (basestring, Path)) else None`

Nuances of Python, statements like this actually evaluate faster than using traditional if/else blocks. Arguably though, just wrap that in parenthesis and Python's implicit line continuation in parenthesis would let you type that in a more readable manner:

```Python
   self.formID = (FormID.EmptyFormID() if master is None
                  else master.formID if isinstance(master, formID)
                  else FormID.RawFormID(master) if objectID is None
                  else FormID.UnvalidatedFormID(GPath(master), objectID) if isinstance(master, (basestring, Path))
                  else None)
```

Other tricks, like:

`[(attr,reduce(getattr, attr.split('.'), self)) for parentRecord in parentRecords if reduce(getattr, attr.split('.'), self) != reduce(getattr, attr.split('.'), parentRecord)]`

Are just sooo much faster than the "naive" way, it's ridiculous. 
Contains both Oblivion and Fallout wrappers that should be split out in
submodules and loaded dynamically.

### Modules

Some of them should be packages too.

#### barb.py
Backup related code. Handles backing up and restoring settings.

#### barg.py
Command line arguments definitions and parsing.

#### bash.py
Startup code

#### bashmon.py
Console app, required for Wrye Morph. bashmon is a monitor
program which handles requests from Breeze582000's OBSE extension.
Current monitor commands are focused exclusively on shapeshifting the player.

#### bass.py
global app-wide constants. Used to avoid circular dependencies.
Could probably move a bit of important constants here.

#### belt.py
Implements the Bash-specific parser for Wizards. Also implements the UI elements for Wizards. Could be split into two files possibly, but the two components are inter-dependent, so it might be easier to just leave it.

#### bish.py
Pretty much developer/modder command line tools. Contents are never
guaranteed to remain the same, or even work. Sort of the trash bin
for random code that shouldn't be part of Wrye Bash for most end users,
but can be very useful for developers or advanced modders (in fact one
function is needed for generating the Oblivion_ids.pkl and Skyrim_ids.pkl
files). Luckily, this file doesn't get picked up by py2exe, so it's not
included in the Standalone version. Consider dropping it (move to meta repo).

#### brec.py
most of the modfile generic reading writing code (a little is still in
bosh.py). Could split it up a little bit.

#### bush.py
Handles game detection, as well as importing values from the applicable game definition file as the 'bush.game' module. Also holds hard-coded data relating to mod file format stuff (the stuff is definitely applicable to Oblivion, and yet to be determined if it's applicable for Skyrim). Some of this isn't format specific, like "ABAT stands for Absorb Attribute", that sort of thing. Some of it is, like the Cobl exhaustion defines. This used to be a file containing Oblivion format/game defines/constants. It's been split off into oblivion.py/skyrim.py slowly as the applicable sections have been addressed - this should be finalized so only game detection stuff remains.

#### bweb.py
Some internets communication code/parsing of specific webpages.
Specifically, parsing a TESNexus page for files available. Since
items here will be used with the multiprocessing module, it needs
to not have any dependencies on the rest of Wrye Bash's files.

#### game/oblivion, game/skyrim
Everything that's game-specific should go in here. Currently, Bash isn't
quite like that, but for Skyrim it is mostly true.

#### libbsa.py
Python wrapper for libbsa

#### liblo.py
Python wrapper for liblo

#### ScriptParser.py
Code for necessary parsing of text into a script language. No keywords,functions,etc are defined here, this is just the framework for a parser (so it's pretty well refactored out of the main Bash code already).