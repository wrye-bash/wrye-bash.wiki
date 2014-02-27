Support for Fallout 3 and Fallout: New Vegas is being implemented in the `wrinklyninja-fallout-support` branch. Known bugs are marked in the issue tracker with the `fallout` label.

Aside from the known bugs, Fallout support currently has the following limitations:

* No "advanced" save file editing.
* No plugin editing beyond the header data.
* No plugin data import or export.
* No Bashed Patch support.

The documentation also needs to be updated with Fallout support information.

### Missing Context Menu Items

The following context menu items are missing when running for FO3 or FNV, and are present in Valda's Wrye Flash port (garybash), or are generic additions visible when running Bash for Oblivion. Note that it is unknown if these features actually work in Flash or not.

#### Mods Tab
##### Column Headers

* File->New Bashed Patch...
* File->New Mod...
* Oblivion.esm-> [Whole menu missing, becomes Fallout3.esm for FO3, becomes FalloutNV.esm for FNV]
* TES4Edit Expert [Becomes FO3Edit Expert for FO3, becomes FNVEdit Expert for FNV]
* Remove Dummy Masters

##### Plugins

* File->Create Dummy Masters
* Mark Mergeable...
* Rebuild Patch...
* List Patch Config...
* Export Patch Config...
* Export-> [Whole menu missing]
* Import-> [Whole menu missing]
* Mod Cleaning-> [Whole menu missing]
* Add Master...
* Copy to Esm/Esp
* Decompile All
* Esmify/Espify Self
* Esmify/Espify Masters
* Version 0.8 [Becomes 0.85 for FO3, becomes 1.32 for FNV]

#### Saves Tab
##### Column Headers

* Oblivion.esm-> [Becomes Fallout3.esm (1.0,1.1,1.4) for FO3]

##### Saves

* Statistics

#### Settings Taskbar Icon

* Export list of allowed/disallowed OBSE plugins [Should be same but FOSE/NVSE]
* Import list of allowed/disallowed OBSE plugins [Should be same but FOSE/NVSE]