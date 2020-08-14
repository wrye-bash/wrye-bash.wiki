Bash's code is split into a jumble of oddly-named source files (which generally indicates
that the file has been around for a long time), as well as some reasonably named ones
(which generally indicates that the file is newer).
This page should help you figure out what's what (originally by
Lojack [here](https://web.archive.org/web/20200213124515/http://forums.bethsoft.com/topic/1399559-relz-wrye-bash/page-2#entry21320560)).
Needs more work - as refactoring freezes please add remaining new modules and
document down to the level of important classes

## Table of Contents
- [1. Core Bash](#core-bash)
  - [1.1. balt.py](#baltpy)
  - [1.2. basher](#basher-package)
  - [1.3. bolt.py](#boltpy)
  - [1.4. bosh](#bosh-package)
  - [1.5. brec](#brec-package)
  - [1.6. cint.py](#cintpy)
  - [1.7. game](#game-package)
  - [1.8. gui](#gui-package)
  - [1.9. patcher](#patcher-package)
  - [1.10. tests](#tests-package)
- [2. Modules](#modules)
  - [2.1. \_\_init\_\_.py](#__init__py)
  - [2.2. _games_lo.py](#_games_lopy)
  - [2.3. archives.py](#_games_lopy)
  - [2.4. barb.py](#barbpy)
  - [2.5. barg.py](#bargpy)
  - [2.6. bash.py](#bashpy)
  - [2.7. bass.py](#basspy)
  - [2.8. belt.py](#beltpy)
  - [2.9. bush.py](#bushpy)
  - [2.10. env.py](#envpy)
  - [2.11. exception.py](#exceptionpy)
  - [2.12. fomod.py](#fomodpy)
  - [2.13. ini_files.py](#ini_filespy)
  - [2.14. initialization.py](#initializationpy)
  - [2.15. load_order.py](#load_orderpy)
  - [2.16. localize.py](#localizepy)
  - [2.17. mod_files.py](#mod_filespy)
  - [2.18. parsers.py](#parserspy)
  - [2.19. ScriptParser.py](#scriptparserpy)
  - [2.20. windows.py](#windowspy)

## Core Bash

Those modules should all be packages (some already split). They define the data model,
the GUI and the patchers.

### balt.py
Used to house a bunch of thin wrappers around wx classes and methods, but
most of them have been heavily refactored and moved to the `gui` package.
Currently still houses the `Link` class and its children, the
`ask*`/`show*` families of popup methods, and `UIList`, the base class of
the GUI lists in Wrye Bash. UIList took the place of Tank (relics of
which are still in balt) and basher.List (not around anymore). The plan is
to refactor and move all of balt into `gui` and `basher`, depending on how
Wrye Bash-specific the code is. See issue
[#190](https://github.com/wrye-bash/wrye-bash/issues/190).

### basher package
Used to be a single file with pretty much all UI classes, user actions
(menu commands, etc), default settings etc. Now it is a package. The goal
is to import from the `gui` package and act as the 'glue' between the data
model (mostly `bosh` and `patcher`) and the GUI which the user interacts
with. Its current layout is:

```
__init.py__        : ex basher.py core, must be further split
constants.py       : constants, will grow
dialogs.py         : subclasses of balt.Dialog (except patcher dialog)
frames.py          : subclasses of wx.Frame (except BashFrame)
gui_fomod.py       : the fomod installer gui
gui_patchers.py    : the gui patcher classes used by the patcher dialog
*_links.py         : menus and buttons (app_buttons.py)
links_init.py      : the initialization functions for menus, defines menu order
patcher_dialog.py  : the patcher dialog
settings_dialog.py : the settings dialog, including all its pages
```
__Never__ import from this package.

### bolt.py
Common functions and classes that are non-UI/wx related. Tons of utility
classes in here - Path, GPath, BinaryFile, unicode functions, CsvReader,
etc, etc. Could (read should) be split fairly easily into submodules, but
still some thought needed for pickling - so 308+.

### bosh package
The data model. Data sources for Bash's UILists. Used to be a single file, now
it is a package. Its current layout is:

```
__init__.py        : AFile, FileInfo and FileInfos - the UIList data stores
_mergeability.py   : temp module - code to check if files are mergeable / ESL-capable
_saves.py          : temp module - Oblivion-only (for now) save file reading/writing
bain.py            : the BAIN backbone classes
bsa_files.py       : reading of BSA files (still needs writing added)
converters.py      : BCFs (BAIN conversion files) reading/writing
cosaves.py         : xSE cosave reading/writing
dds_files.py       : reading and writing of DDS files - pre-alpha at best
faces.py           : Oblivion-only (for now) code for importing/exporting NPC faces
loot_conditions.py : evaluation of LOOT conditions
loot_parser.py     : parsing of LOOT masterlists, provides a high-level API for
                     retrieving info from them
mods_metadata.py   : LOOT support, mod checker, ITM & UDR reporting
omods.py           : code for unpacking OMOD files (from OBMM) into projects
save_headers.py    : reading/writing the headers of save files
```

### brec package
The heart of PBash. Defines generic classes for reading, manipulating
and writing records. The `game/*/records.py` definitions use these
classes as building blocks to create their record definitions.
The classes all have a prefix to separate them into three categories:
- Mel* - Defines an **el**ement - sometimes this is a full subrecord,
         but some (e.g. `MelGroups`) are used to build complex
         subrecord structures. These are the 'building blocks'
         mentioned above
- Mre* - Defines a **re**cord type
- Mob* - Defines a (potentially nested and thus fairly complex)
         group of records (ob probably stands for '**ob**jects').
         Examples are CELL, DIAL and WRLD

Its current layout is:

```
__init__.py          : the central import point, *only* import from here
advanced_elements.py : complex Mel* classes, often involve conditional loading
basic_elements.py    : houses most of the Mel* classes
common_records.py    : Mre* classes and base classes for commonly used record types
common_subrecords.py : Mel* classes that define commonly used subrecords
mod_io.py            : low-level classes for reading and writing bytes
record_groups.py     : houses all Mob* classes
record_structs.py    : abstract base classes and APIs for representing records and
                       subrecords in memory
utils_constants.py   : misc stuff that didn't fit elsewhere/needs to be imported
                       everywhere in brec
```

### cint.py
CBash Python interface. Defines Python classes as wrappers around the
CBash API. It's very hard to read, because it's been written in syntax
to maximize performance everywhere possible, using statements like:

```python
self.formID = FormID.EmptyFormID() if master is None else master.formID if isinstance(master, FormID) else FormID.RawFormID(master) if objectID is None else FormID.UnvalidatedFormID(GPath(master), objectID) if isinstance(master, (basestring, Path)) else None
```

Nuances of Python, statements like this actually evaluate faster than
using traditional if/else blocks. Arguably though, just wrap that in
parenthesis and Python's implicit line continuation in parenthesis
would let you type that in a more readable manner:

```Python
self.formID = (FormID.EmptyFormID() if master is None
               else master.formID if isinstance(master, formID)
               else FormID.RawFormID(master) if objectID is None
               else FormID.UnvalidatedFormID(GPath(master), objectID) if isinstance(master, (basestring, Path))
               else None)
```

Other tricks, like:

```python
[(attr,reduce(getattr, attr.split('.'), self)) for parentRecord in parentRecords if reduce(getattr, attr.split('.'), self) != reduce(getattr, attr.split('.'), parentRecord)]
```

Are just sooo much faster than the "naive" way, it's ridiculous. 
Contains both Oblivion and Fallout wrappers that should be split out in
submodules and loaded dynamically.

### game package
Contains game-specific constants, record definitions and patchers. Most
game-specific stuff is here now, but it's still a WIP that we're constantly
moving more stuff into. Every sub-package in this package implements a single
new game, so to add support for a new game, you just need to create a new
sub-package in here. Its current layout is (substitute the name of any
game for {game_name}):

```
__init__.py : GameInfo, base class that provides common defaults
{game_name}
 |- patcher           : may contain files implementing any game-specific patchers for this game
    |- __init__.py    : initializes game-specific patchers, if applicable
 |- __init__.py       : the GameInfo override, stores game info, ESP info, CK info, etc.
 |- constants.py      : constants that are too large to comfortably store in __init__.py
 |- default_tweaks.py : INI tweaks that come shipped with WB
 |- records.py        : record definitions for plugin files (ESP/ESM/etc.)
 |- vanilla_files.py  : a list of every file in the 'Data' folder in a vanilla installation
                        if you want to know why this is separate, look at skyrim/vanilla_files.py
```

### gui package
Defines abstractions over wxPython, allowing the rest of WB's code
to be unaware of the underlying GUI library and its quirks. The eventual
goal is for this to only be imported by `basher`, which will act as the
'glue' between the data model and the GUI representation defined by this
package - so do *not* introduce new imports in other files. The ones in
`belt` have to go at some point (hard due to how tangled up the wizard
GUI is with the parser/interpreter).

Every abstraction over a wx widget here is called a 'component', based
on the `_AComponent` class. Event-based programming is handled via
`EventHandler`, which each component uses to wrap wx events. You can
then subscribe to these handlers to receive only the important parts
of events, without exposing the underlying complexity of wx's event
objects. See the docstring in `events.py` for a detailed tutorial.

Work is still underway (see issue
[#190](https://github.com/wrye-bash/wrye-bash/issues/190)), but the
current layout is:

```
__init__.py          : the central import point, *only* import from here
base_components.py   : basic components that the rest of the package relies on
buttons.py           : buttons, with many options for behavior and look
checkables.py        : components that can be in one of two states, checked or unchecked
combos.py            : high-level components formed by combining other components
doc_viewer.py        : can render various document types (HTML, PDF, text, etc.) in WB's GUI
events.py            : event handling, see text above and this module's docstring
layouts.py           : defines how components are organized on the screen - the heart of this
                       package
list_ctrl.py         : lists of elements - still very WIP
misc_components.py   : the kitchen sink - mostly intended to be a temporary place to put classes
                       until enough similar ones accumulate, then break them into a new module
multi_choices.py     : components that offer a choice from several possible values
text_components.py   : components for displaying and allowing users to enter/edit text
top_level_windows.py : windows and dialogs - still somewhat WIP
```

### patcher package
Contains the implementation of the PBash and CBash patchers. Used to be in
bosh.py, but is now its own package. Its current layout is:

```
__init__.py    : some leftover utility functions
base.py        : abstract base classes for the patchers
patch_files.py : code for writing the Bashed Patch files
patchers
 |- __init__.py            : empty, just some docs
 |- _cbash_importers.py    : Temp module, CBash versions of 'Import X' patchers
 |- _shared.py             : Temp module, shared classes between PBash and CBash
 |- base.py                : PBash/CBash-specific base classes
 |- mergers.py             : 'Import X' patchers that merge changes
 |- multitweak_actors.py   : the 'Tweak Actors' patcher
 |- multitweak_assorted.py : the 'Tweak Assorted' patcher
 |- multitweak_clothes.py  : the 'Tweak Clothes' patcher
 |- multitweak_names.py    : the 'Tweak Names' patcher
 |- multitweak_settings:py : the 'Tweak Settings' patcher
 |- preservers.py          : 'Import X' patchers that carry forward changes
 |- races_multitweaks.py   : the 'Race Records' patcher - must become three patchers
 |- special.py             : the 'Leveled Lists', 'FormID Lists' and 'Contents Checker' patchers
```

### tests package
Contains pytest test cases for Wrye Bash functionality. Layout is still
in flux, but has somewhat crystallized around mirroring the layout of
Bash itself, with `test_` prefixed to every package and file.

`test_resources` is a submodule containing binary blobs used for testing
(e.g. saves, BSAs, plugins, etc.). Tracking issue is
[#508](https://github.com/wrye-bash/wrye-bash/issues/508).

## Modules

Some of these should be packages too.

### \_\_init\_\_.py
Empty.

### _games_lo.py
Game-specific load order handling code. Temp module, was meant to handle
all game-specific code, but that's now the `game` package's job. To be
used only by `load_oder.py`, do **not** import it otherwise!

### archives.py
Code for interacting with 7zip to create, list and extract archives
(e.g. `.7z`, `.rar`, `.zip`).

### barb.py
Backup related code. Handles backing up and restoring settings.

### barg.py
Command line arguments definitions and parsing.

### bash.py
Startup code (see also `initialization.py` below and `Wrye Bash Launcher.pyw`)

### bass.py
Global app-wide constants. Used to avoid circular dependencies.
Could probably move a bit of important constants here.

### belt.py
Implements the Bash-specific parser for Wizards. Also implements
the GUI elements for Wizards. Could be split into two files
possibly, but the two components are inter-dependent, so it
might be easier to just leave it.

### bush.py
Handles game detection, as well as importing values from the
applicable game definition package as the 'bush.game' module.
Used to contain a bunch of game-specific constants, but those
have slowly been moved into `game/*/constants.py` over time.

### env.py
WIP module to encapsulate environment access. Mostly contains
OS-specific code to access the registry, get certain
environment variables, read app icons and file versions,
batch-copy and batch-move files, handle UAC, etc.

### exception.py
Houses almost all custom exceptions defined by Wrye Bash.

### fomod.py
The backend of the FOMOD installer. Handles parsing of the
XML files, evaluation of conditions and determining the final
list of files to install based on conditions and user choices.

### ini_files.py
A minimally invasive INI parser/writer, meaning that it
will make as few changes as possible to any INIs edited with
it. Used for almost all INI handling done by Wrye Bash. Used
to sit in `bosh`, but moved here after it turned out to be
important for early boot, load order management, etc.

### initialization.py
Provides some startup functions to `bash.py`. Created to
decouple the 'restore settings' feature from the rest of
the boot procedure - see
https://github.com/wrye-bash/wrye-bash/issues/390.

### load_order.py
Implements a mix of high-level and low-level load order
management methods - see also `bosh.modInfos` for some
more high-level ones.

### localize.py
Contains localization-related methods. Split off from `bash.py`
and `bolt.py`, the most important methods are for loading and
dumping translation files.

### mod_files.py
Contains the high-level entry point for reading and writing
plugin files via PBash (in the form of LoadFactory and
ModFile) as well as a few related utility classes.

### parsers.py
Contains classes implementing so-called 'parsers', which can
read both CSV files as well as plugin files and can be used
to convert between those two formats. This is how the
'Export/Import X' menu options are implemented.

### ScriptParser.py
Code for parsing text into a script language. No keywords,
functions, etc are defined here, this is just the framework
for a parser (so it's pretty well refactored out of the main
Bash code already).

### windows.py
Contains Windows-specific code - mostly a ctypes-based
`TaskDialog` wrapper.