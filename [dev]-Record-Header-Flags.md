Consolidates all the information on record header flags, since it's scattered all over the place: WB code both in `MreRecord` and in some individiual records, xEdit code, UESP. As of [bbb8fa20c798ca6ae5c448a721ed635df8e46ebd](https://github.com/wrye-bash/wrye-bash/commit/bbb8fa20c798ca6ae5c448a721ed635df8e46ebd), these are split by game and record type.

Resources:
- [UESP](https://en.uesp.net/wiki/Oblivion_Mod:Mod_File_Format#Records) - minimal information, superseded by below references
- xEdit: Search for `wbRecordFlags` to find all usages
  - [TES4][TES4.HeaderFlags]
  - [TES5](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas)
  - [FO3](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO3.pas)
  - [FO4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas)
  - [FNV](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFNV.pas)
 - Wrye Bash: [All Flags][WB.HeaderFlags] - many comments appear to be pulled from xEdit comments, although there is more information with regards to FNV here (but then some of it seems wrong too, e.g. the non-playable flag). - Edit: nearly all of it was wrong and applied to Skyrim instead.

# (TES4) Oblivion

- - General header flags: [xEdit][TES4.HeaderFlags]

| Bit | Hex        | Record(s) | Description       | Notes |
| --- | ---------- | --------- | ----------------- | ----- |
| 0   | 0x00000001 | TES4      | ESM (master) flag |
| 1   | 0x00000002 |           |                   |
| 2   | 0x00000004 |           |                   |
| 3   | 0x00000008 |           |                   |
| 4   | 0x00000010 |           |                   |
| 5   | 0x00000020 | All       | Deleted           |
| 6   | 0x00000040 | REGN?     | Border region     | REGN in TES5
| 7   | 0x00000080 | HAZD?     | Turn off fire     | PHZD in TES5
| 6-7 | 0x000000C0 | MISC      | Use ActorValue    | Might actually encode an int
| 8   | 0x00000100 |           |                   |
| 9   | 0x00000200 | REFR to LIGH? | Casts shadows     | REFR to LIGH in TES5
| 10  | 0x00000400 | ?         | Quest item        |
|     |            | REFR?, ACRE?, ACHR? | Persistent reference |
|     |            | LSCR?     | Show in menu      | LSCR in TES5, but *main* menu
| 11  | 0x00000800 | ?         | Initially disabled |
| 12  | 0x00001000 | ?         | Ignored           |
| 13  | 0x00002000 |           |                   |
| 14  | 0x00004000 |           |                   |
| 15  | 0x00008000 | STAT?     | Visible when distant | STAT+ in TES5
| 16  | 0x00010000 |           |                   |
| 17  | 0x00020000 | ACTI?     | Dangerous         | ACTI+ in TES5
|     | 0x00020000 | CELL?     | Off limits (interior cell) |
| 18  | 0x00040000 | All       | Compressed        |
| 19  | 0x00080000 | CELL?, WRLD? | Can't wait        | CELL, WRLD in TES5

# (TES5) Skyrim LE and SE

- Came out after FO3, shares much in common with it (based on FO3?)
- PXXX is shorthand for placed object types: PARW, PBAR, PBEA, PCON, PFLA, PGRE, PHZD, PMIS
- General header flag comments: [xEdit][TES5.HeaderFlags]

| Bit | Hex        | Record(s)         | Description       | Notes |
| --- | ---------- | ----------------- | ----------------- | ----- |
| 0   | 0x00000001 | [TES4][TES5.TES4] | ESM (master) flag |
| 1   | 0x00000002 | [TES4][TES5.TES4] | Altered           | Editor only
| 2   | 0x00000004 | [AMMO][TES5.AMMO], [ARMO][TES5.ARMO], [EYES][TES5.EYES], [HDPT][TES5.HDPT], [PERK][TES5.PERK], [CLFM][TES5.CLFM], [KEYM][TES5.KEYM], [MISC][TES5.MISC], [WEAP][TES5.WEAP] | Not playable | 
|     |            | [STAT][TES5.STAT] | Never fades       |
|     |            | [TES4][TES5.TES4] | Checked           | Editor only
| 3   | 0x00000008 | [TES4][TES5.TES4] | Active            | Editor only
| 4   | 0x00000010 | [TES4][TES5.TES4] | Optimized file    | Editor only?
| 5   | 0x00000020 | All               | Deleted           |
|     |            | [TES4][TES5.TES4] | Temp ID Owner     | ?
| 6   | 0x00000040 | [ACTI][TES5.ACTI] | Has tree LOD      |
|     |            | [REGN][TES5.REGN] | Border region     |
|     |            | [STAT][TES5.STAT] | Has tree LOD      |
|     |            | [REFR][TES5.REFR] | Hidden from local map | REFR to DOOR
|     |            | [GLOB][TES5.GLOB] | Constant          |
|     |            | [RELA][TES5.RELA] | Secret            |
|     |            | [ARMO][TES5.ARMO] | Shield            |
| 7   | 0x00000080 | [TES4][TES5.TES4] | Localized         |
|     |            | [PXXX][TES5.PXXX] | Turn off fire |
|     |            | [SHOU][TES5.SHOU] | Treat spells as powers |
|     |            | [STAT][TES5.STAT] | Add-on LOD object |
|     |            | [FURN][TES5.FURN] | Is perch          |
| 8   | 0x00000100 | [ACTI][TES5.ACTI], [MSTT][TES5.MSTT] | Must update anims |
|     |            | [REFR][TES5.REFR] | Inaccessible      | REFR to DOOR
|     |            | [REFR][TES5.REFR] | Doesn't light water | REFR to LIGH
|     |            | [TES4][TES5.TES4] | Precalc data only | ?
| 9   | 0x00000200 | [ACTI][TES5.ACTI], [TACT][TES5.TACT], [MSTT][TES5.MSTT], [REFR][TES5.REFR], [STAT][TES5.STAT] | Hidden from local map | REFR to ACTI, STAT, TREE, FLOR
|     |            | [REFR][TES5.REFR] | Casts shadows     | REFR to LIGH
|     |            | [REFR][TES5.REFR] | Motion blur       | REFR to MSTT
|     |            | [ACHR][TES5.ACHR] | Starts dead       |
|     |            | [ANIO][TES5.ANIO] | Unknown 9         | always present in updated records, not in Skyrim.esm
|     |            | [TES4][TES5.TES4] | ESL flag          | SSE only
| 10  | 0x00000400 | [LSCR][TES5.LSCR] | Displays in main menu |
|     |            | ?                 | Quest item        |
|     |            | [ACHR][TES5.ACHR], [PXXX][TES5.PXXX], [CELL][TES5.CELL] | Persistent reference |
| 11  | 0x00000800 | [ACHR][TES5.ACHR], [PXXX][TES5.PXXX], [REFR][TES5.REFR] | Initially disabled | 
|     |            | [STAT][TES5.STAT] | Unknown 11        | Present in Skyrim.esm but can't be set
| 12  | 0x00001000 | ?                 | Ignored           |
| 13  | 0x00002000 | [INFO][TES5.INFO] | Actor Changed     |
|     |            | [REFR][TES5.REFR] | Sky marker        | REFR to ACTI, STAT, TREE, FLOR
| 14  | 0x00004000 |                   |                   |
| 15  | 0x00008000 | [STAT][TES5.STAT], [ACTI][TES5.ACTI], [CONT][TES5.CONT], [DOOR][TES5.DOOR], [FURN][TES5.FURN], [MSTT][TES5.MSTT], [REFR][TES5.REFR], [TREE][TES5.TREE] | Has distant LOD    | aka Visible when distant.  REFR to ACTI, STAT, TREE, FLOR
| 16  | 0x00010000 | [ACTI][TES5.ACTI], [TACT][TES5.TACT], [CONT][TES5.CONT], [DOOR][TES5.DOOR], [FURN][TES5.FURN], [MSTT][TES5.MSTT], [LIGH][TES5.LIGH] | Random animation start |
|     |            | [REFR][TES5.REFR] | Full LOD          | 
|     |            | [REFR][TES5.REFR] | Never fades       | REFR to LIGH
|     |            | [STAT][TES5.STAT] | Unknown 16        | Present in Skyrim.esm but can't be set
| 17  | 0x00020000 | [ACTI][TES5.ACTI] | Dangerous         |
|     |            | [REFR][TES5.REFR] | Doesn't light landscape | REFR to LIGH
|     |            | [SLGM][TES5.SLGM] | Can hold NPC's soul |
|     |            | [STAT][TES5.STAT] | Use high-detail LOD texture |
|     |            | [CELL][TES5.CELL] | Off limits        | Interior CELL
|     |            | [TACT][TES5.TACT] | Radio Station     |
|     |            | [LIGH][TES5.LIGH] | Portal-strict     |
| 18  | 0x00040000 | All               | Compressed        |
| 19  | 0x00080000 | [STAT][TES5.STAT], [MSTT][TES5.MSTT] | Has currents       |
|     |            | [CELL][TES5.CELL], [WRLD][TES5.WRLD] | Can't wait         |
|     |            | [CSTY][TES5.CSTY] | Allow dual wielding |
|     |            | [RACE][TES5.RACE] | Critter?          |
| 20  | 0x00100000 | [ACTI][TES5.ACTI] | Ignore object interaction |
| 21  | 0x00200000 | ?                 | Used in memory change form | So...runtime only? Or maybe save files?
| 22  | 0x00400000 |                   |                   |
| 23  | 0x00800000 | [ACTI][TES5.ACTI], [DOOR][TES5.DOOR], [FURN][TES5.FURN], [STAT][TES5.STAT] | Is marker          |
| 24  | 0x01000000 |                   |                   |
| 25  | 0x02000000 | [ACTI][TES5.ACTI], [CONT][TES5.CONT], [MSTT][TES5.MSTT], [LIGH][TES5.LIGH], [STAT][TES5.STAT] | Obstacle           |
|     |            | [REFR][TES5.REFR], [ACHR][TES5.ACHR] | No AI Acquire      | REFR to LIGH, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
| 26  | 0x04000000 | [ACTI][TES5.ACTI], [CONT][TES5.CONT], [MSTT][TES5.MSTT], [REFR][TES5.REFR], [STAT][TES5.STAT] | NavMesh filter     | REFR to non- LIGH, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
|     |            | [NAVM][TES5.NAVM] | Auto generate     |
| 27  | 0x08000000 | [ACTI][TES5.ACTI], [CONT][TES5.CONT], [MSTT][TES5.MSTT], [REFR][TES5.REFR], [STAT][TES5.STAT] | NavMesh bounding box | REFR to non- LIGH, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
| 28  | 0x10000000 | [STAT][TES5.STAT] | Show in world map |
|     |            | [FURN][TES5.FURN] | Must exit to talk | Talking furniture?
|     |            | [PXXX][TES5.PXXX], [REFR][TES5.REFR] | Reflected by auto water |
| 29  | 0x20000000 | [ACTI][TES5.ACTI], [FURN][TES5.FURN], [IDLM][TES5.IDLM] | Child can use      |
|     |            | [REFR][TES5.REFR], [ACHR][TES5.ACHR], [PXXX][TES5.PXXX] | Don't Havok settle | REFR to ACTI, STAT, TREE, FLOR, CONT, DOOR, LIGH, MSTT, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
|     |            | [ALCH][TES5.ALCH] | Medicine          |
|     |            | [NPC_][TES5.NPC_] | Bleed-out override|
| 30  | 0x40000000 | [ACTI][TES5.ACTI], [CONT][TES5.CONT], [MSTT][TES5.MSTT], [REFR][TES5.REFR], [STAT][TES5.STAT]| NavMesh ground | REFR to non- ACTI, STAT, TREE, FLOR, DOOR, LIGH, MSTT, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
|     |            | [REFR][TES5.REFR], [PXXX][TES5.PXXX]| No respawn         | REFR to ACTI, STAT, TREE, FLOR, DOOR, LIGH, MSTT, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
| 31  | 0x80000000 | [REFR][TES5.REFR] | Multi bound       |
|     |            | [NAVM][TES5.NAVM] | NavMesh gen cell  |

# (FO3, FNV) Fallout 3 and Fallout: New Vegas

- Game is based on TES4, but came before Skyrim and shares a lot in common with Skyrim
- Also note, a lot of the "FNV Only?" comments are due to these flags showing up in xEdit's FO3 definitions, but showing up in Wrye Bash's as `{FNV}`.
- Fallout: New Vegas is directly based on FO3
- General header flags in [xEdit - FO3][FO3.HeaderFlags], [xEdit - FNV][FNV.HeaderFlags]

| Bit | Hex        | Record(s) | Description       | Notes |
| --- | ---------- | --------- | ----------------- | ----- |
| 0   | 0x00000001 | TES4      | ESM flag
| 1   | 0x00000002
| 2   | 0x00000004 | TES4      | Plugin selected   | Editor only
|     |            | [ARMO][WB.HeaderFlags] | Not playable | **FNV Only**?
| 3   | 0x00000008 | TES4      | Plugin active     | Editor only
|     |            | ?         | Form cannot be saved | Runtime only - related to saves records?
| 4   | 0x00000010 | TES4      | Plugin cannot be active or selected | Editor only
|     |            | ?         | Form initialized  | Runtime only - related to loading records from saves?
| 5   | 0x00000020 | All?      | Deleted
| 6   | 0x00000040 | [REGN][WB.HeaderFlags]     | Border region     |
|     |            | [ACTI][WB.HeaderFlags], [STAT][WB.HeaderFlags] | Has tree LOD | Definitely in FNV. In FO3? See also TES5
|     |            | GLOB?     | Constant          | see TES5
|     |            | [REFR][WB.HeaderFlags]?     | Hidden from local map | REFR to DOOR? (see TES5)
|     |            | TES4      | Plugin endian     | **FNV Only** - does FNV allow different endian-ness in its plugins?
| 7   | 0x00000080 | ?         | Turn off fire     | Placed object type? (see TES5)
|     |            | [STAT][WB.HeaderFlags] | Add-on LOD object | **FNV Only**
| 8   | 0x00000100 | [REFR][WB.HeaderFlags]?| Inaccessible      | REFR to DOOR? (see TES5)
|     |            | [ACTI][WB.HeaderFlags] | Must update anims | **FNV Only**
|     |            | [REFR][WB.HeaderFlags] | Doesn't light water | REFR to LIGH (see TES5)
| 9   | 0x00000200 | [REFR][WB.HeaderFlags]?     | Casts shadows     | REFR to LIGH? (see TES5)
|     |            | [REFR][WB.HeaderFlags] | Motion blur       | REFR to ???? (see TES5)
|     |            | [REFR][WB.HeaderFlags] | Casts shadows     | REFR to ???? (see TES5)
|     |            | [ACTI][WB.HeaderFlags] | Hidden from local map | **FNV Only**? Note xEdit doesn't have "Hidden" in the description, but that's inconsistent with other games, see TES5, FO4
| 10  | 0x00000400 | ?         | Quest Item
|     |            | REFR?, CELL| Persistent reference | see TES5
|     |            | [LSCR][FNV.LSCR] | Show in main menu | FNV only
| 11  | 0x00000800 | ?         | Initially disabled| see TES5 - Placed object and reference types?
| 12  | 0x00001000 | ?         | Ignored
| 13  | 0x00002000 | ?         | No voice filter | **FNV Only**?
| 14  | 0x00004000 | [STAT][WB.RecordFlags] | Cannot save       | Runtime only, **FNV Only**?
| 15  | 0x00008000 | [STAT][WB.RecordFlags], others? | Visible when distant | aka Has distant LOD
| 16  | 0x00010000 | [ACTI][WB.HeaderFlags] | Random animation start | see TES5 (**FNV Only**?)
|     |            | [REFR][WB.HeaderFlags]? | High priority LOD | REFR to non-LIGH? Same as "Is full LOD" in FO4?
|     |            | [REFR][WB.HeaderFlags]? | Never fades | REFR to LIGH? see TES5
| 17  | 0x00020000 | [ACTI][WB.HeaderFlags] | Dangerous | **FNV Only**?
|     |            | CELL?     | Off limits        | Interior CELL
|     |            | [TACT][WB.HeaderFlags] | Radio station     | See TES5
|     |            | [REFR][WB.HeaderFlags] | Doesn't light landscape | REFR to LIGH? see TES5
| 18  | 0x00040000 | All       | Compressed
| 19  | 0x00080000 | CELL? WRLD? | Can't wait      | See TES5
|     |            | [STAT][WB.RecordFlags], ???? | Platform specific texture
|     |            | [STAT][WB.RecordFlags]?, ???? | Dead              | Maybe ACRE/ACHR?
|     |            | [STAT][WB.RecordFlags] | Has currents | **FNV Only**? (see also FO4)
| 20  | 0x00100000 | [ACTI][WB.HeaderFlags] | Ignore object interaction | **FNV Only?**
| 21  | 0x00200000 | ?         | Load started      | Runtime only? Set when beginning load from save
| 22  | 0x00400000 |
| 23  | 0x00800000 | [ACTI][WB.HeaderFlags] | Is marker | **FNV Only**?
| 24  | 0x01000000 | ?         | Destructible      | Runtime only
| 25  | 0x02000000 | [ACTI][WB.HeaderFlags] | Obstacle  | see TES5, definitely in FNV:ACTI
|     |            | [REFR][WB.HeaderFlags]?| No AI acquire     | see TES5, probably others
| 26  | 0x04000000 | [ACTI][WB.HeaderFlags] | NavMesh filter    | see TES5, definitely in FNV:ACTI
| 27  | 0x08000000 | [ACTI][WB.HeaderFlags] | NavMesh bounding box | see TES5, definitely in FNV:ACTI
| 28  | 0x10000000 | [STAT][WB.HeaderFlags]? | non Pipboy        | Probably not STAT actually
|     |            | [STAT][WB.HeaderFlags] | Show in world map | **FNV Only**? This is probably the right one, see FO4
|     |            | [STAT][WB.HeaderFlags]?| Reflected by auto water | This is probably doesnt apply to STAT, see FO4 and TES5
|     |            | [REFR][WB.HeaderFlags]?| Refracted by auto water | Probaly just *reflected* and, see above
| 29  | 0x20000000 | [ACTI][WB.HeaderFlags] | Child can use     | see TES5, definitely in FNV:ACTI
|     |            | [REFR][WB.HeaderFlags]?| Don't Havok settle | see FO4, possibly more records
| 30  | 0x40000000 | [ACTI][WB.HeaderFlags] | NavMesh ground    | see TES5, definitely in FNV:ACTI
|     |            | [REFR][WB.HeaderFlags]? | No respawn | see FO4
| 31  | 0x80000000 | [REFR][WB.HeaderFlags]? | Multibound | see FO4

# (FO4) Fallout 4

- Game is based on TES5
- PXXX is shorthand for placed object types: PARW, PBAR, PBEA, PCON, PFLA, PGRE, PHZD, PMIS
- General header flag comments: [xEdit][FO4.HeaderFlags]

| Bit | Hex        | Record(s)        | Description       | Notes |
| --- | ---------- | ---------------- | ----------------- | ----- |
| 0   | 0x00000001 | [TES4][FO4.TES4] | ESM flag
| 1   | 0x00000002 |
| 2   | 0x00000004 | [ACTI][FO4.ACTI] | Never fades
|     |            | [AMMO][FO4.AMMO], [ARMO][FO4.ARMO], [EYES][FO4.EYES], [HDPT][FO4.HDPT], [PERK][FO4.PERK], [CLFM][FO4.CLFM] | Not playable
|     |            | [FURN][FO4.FURN] | Has container
|     |            | [REFR][FO4.REFR] | Minimal use door | REFR to DOOR
|     |            | [STAT][FO4.STAT] | Heading marker
| 3   | 0x00000008 |
| 4   | 0x00000010 | [ACTI][FO4.ACTI], [DOOR][FO4.DOOR], [STAT][FO4.STAT] | Non occluder
|     |            | [FURN][FO4.FURN] | ?
|     |            | [REFR][FO4.REFR] | Ground piece    | REFR to non- DOOR, LIGH, ADDN
|     |            | [TES4][FO4.TES4] | Optimized       | Editor only?
| 5   | 0x00000020 |
| 6   | 0x00000040 | [ARMO][FO4.ARMO] | Shield
|     |            | [ARMA][FO4.ARMA] | No underarmor scaling
|     |            | [GLOB][FO4.GLOB] | Constant
|     |            | [INFO][FO4.INFO] | Info group
|     |            | [REFR][FO4.REFR] | Hidden from local map | REFR to DOOR
|     |            | [REGN][FO4.REGN] | Border region
|     |            | [STAT][FO4.STAT] | Has tree LOD | Comment in xEdit code makes this seem unsure
| 7   | 0x00000080 | [PXXX][FO4.PXXX] | Turn off fire
|     |            | [CELL][FO4.CELL] | No pre vis
|     |            | [FURN][FO4.FURN] | Is perch
|     |            | [INFO][FO4.INFO] | Exclude from export
|     |            | [STAT][FO4.STAT] | Add-on LOD object
|     |            | [TES4][FO4.TES4] | Localized
| 8   | 0x00000100 | [ACTI][FO4.ACTI], [MSTT][FO4.MSTT] | Must update anims
|     |            | [REFR][FO4.REFR] | LOD respects enable state | REFR to non- CONT, TERM, DOOR, LIGH, MSTT, ADDN, ALCH, BOOK, SCRL, AMMO, ARMO, INGR, KEYM, MISC, FURN, WEAP
|     |            | [REFR][FO4.REFR] | Inaccessible | REFR to DOOR
|     |            | [REFR][FO4.REFR] | Dosn't light water | REFR to LIGH 
| 9   | 0x00000200 | [ACHR][FO4.ACHR] | Starts dead
|     |            | [ACTI][FO4.ACTI], [TACT][FO4.TACT], [MSTT][FO4.MSTT], [REFR][FO4.REFR], [STAT][FO4.STAT] | Hidden from local map | REFR to ACTI, STAT, SCOL, TREE
|     |            | [ANIO][FO4.ANIO], [ARMA][FO4.ARMA] | ?
|     |            | [REFR][FO4.REFR] | Casts shadows | REFR to LIGH
|     |            | [REFR][FO4.REFR] | Motion blur | MSTT
|     |            | [TES4][FO4.TES4] | ESL flag
| 10  | 0x00000400 | [ACHR][FO4.ACHR], [PXXX][FO4.PXXX], [CELL][FO4.CELL], [REFR][FO4.REFR] | Persistent
|     |            | [ACTI][FO4.ACTI], [STAT][FO4.STAT] | Headtracking marker
|     |            | [ARMO][FO4.ARMO] | ?
|     |            | [LSCR][FO4.LSCR] | Displays in main menu
| 11  | 0x00000800 | [ACHR][FO4.ACHR], [PXXX][FO4.PXXX], [REFR][FO4.REFR] | Initially disabled
|     |            | [ACTI][FO4.ACTI], [MSTT][FO4.MSTT], [STAT][FO4.STAT] | Use as platform
|     |            | [LCTN][FO4.LCTN] | Interior CELLs use Ref location for world map player marker
|     |            | [KEYM][FO4.KEYM], [MISC][FO4.MISC] | Calc value from components
| 12  | 0x00001000 |
| 13  | 0x00002000 | [ACHR][FO4.ACHR] | Starts unconscious
|     |            | [ACTI][FO4.ACTI], [MSTT][FO4.MSTT], [KEYM][FO4.KEYM], [MISC][FO4.MISC], [STAT][FO4.STAT] | Pack-in use only
|     |            | [FURN][FO4.FURN] | ?
|     |            | [INFO][FO4.INFO] | Actor changed
| 14  | 0x00004000 | [LCTN][FO4.LCTN], [QUST][FO4.QUST] | Partial form | Allows to inherit some subrecords from its master
| 15  | 0x00008000 | [ACTI][FO4.ACTI], [CONT][FO4.CONT], [DOOR][FO4.DOOR], [FURN][FO4.FURN], [MSTT][FO4.MSTT], [REFR][FO4.REFR], [STAT][FO4.STAT] | Has distant LOD | REFR to ACTI, STAT, SCOL, TREE
|     |            | [ARMO][FO4.ARMO] | ?
|     |            | [AACT][FO4.AACT] | Restricted
|     |            | [LSCR][FO4.LSCR] | No rotation
| 16  | 0x00010000 | [ACTI][FO4.ACTI], [TACT][FO4.TACT], [CONT][FO4.CONT], [DOOR][FO4.DOOR], [FURN][FO4.FURN], [MSTT][FO4.MSTT], [LIGH][FO4.LIGH] | Random animation start
|     |            | [REFR][FO4.REFR] | Is full LOD | REFR to non-LIGH
| 17  | 0x00020000 | [ACTI][FO4.ACTI] | Dangerous
|     |            | [TACT][FO4.TACT] | Radio station
|     |            | [CELL][FO4.CELL] | Off limits
|     |            | [LIGH][FO4.LIGH] | ?
|     |            | [STAT][FO4.STAT] | Uses HD LOD texture
| 18  | 0x00040000 | All?             | Compressed
| 19  | 0x00080000 | [CELL][FO4.CELL] | Can't wait
|     |            | [CSTY][FO4.CSTY] | Allow dual wielding
|     |            | [MSTT][FO4.MSTT], [STAT][FO4.STAT] | Has currents
|     |            | [RACE][FO4.RACE] | ?
| 20  | 0x00100000 | [ACTI][FO4.ACTI] | Ignore object interaction
| 21  | 0x00200000 |
| 22  | 0x00400000 |
| 23  | 0x00800000 | [ACTI][FO4.ACTI], [DOOR][FO4.DOOR], [FURN][FO4.FURN], [STAT][FO4.STAT] | Is marker
| 24  | 0x01000000 |
| 25  | 0x02000000 | [ACHR][FO4.ACHR], [REFR][FO4.REFR] | No AI acquire | REFR to CONT, TERM, LIGH, ALCH, BOOK, SCRL, AMMO, ARMO, INGR, KEYM, MISC, FURN, WEAP
|     |            | [ACTI][FO4.ACTI], [CONT][FO4.CONT], [MSTT][FO4.MSTT], [LIGH][FO4.LIGH], [STAT][FO4.STAT] | Obstacle
|     |            | [FURN][FO4.FURN] | Power armor
| 26  | 0x04000000 | [ACTI][FO4.ACTI], [CONT][FO4.CONT], [MSTT][FO4.MSTT], [REFR][FO4.REFR], [STAT][FO4.STAT] | NavMesh filter | REFR to non- LIGH, ADDN, ALCH, BOOK, SCRL, AMMO, ARMO, INGR, KEYM, MISC, FURN, WEAP
|     |            | [NAVM][FO4.NAVM] | Auto generate
| 27  | 0x08000000 | [ACTI][FO4.ACTI], [CONT][FO4.CONT], [MSTT][FO4.MSTT], [REFR][FO4.REFR], [STAT][FO4.STAT] | NavMesh bounding box | REFR to non- LIGH, ADDN, ALCH, BOOK, SCRL, AMMO, ARMO, INGR, KEYM, MISC, FURN, WEAP
| 28  | 0x10000000 | [PXXX][FO4.PXXX], [REFR][FO4.REFR] | Reflected by auto water | REFR to non- CONT, TERM, DOOR
|     |            | [FURN][FO4.FURN] | Must exit to talk
|     |            | [LIGH][FO4.LIGH] | Portal-strict
|     |            | [STAT][FO4.STAT] | Show in world map | Sky CELL only
| 29  | 0x20000000 | [ACHR][FO4.ACHR], [PXXX][FO4.PXXX], [REFR][FO4.REFR] | Don't Havok settle | REFR to ACTI, STAT, SCOL, TREE, CONT, TERM, DOOR, LIGH, MSTT, ADDN, ALCH, BOOK, SCRL, AMMO, ARMO, INGR, KEYM, MISC, FURN, WEAP
|     |            | [ACTI][FO4.ACTI], [FURN][FO4.FURN], [IDLM][FO4.IDLM] | Child can use
|     |            | [NPC_][FO4.NPC_] | Bleedout override
| 30  | 0x40000000 | [ACTI][FO4.ACTI], [CONT][FO4.CONT], [MSTT][FO4.MSTT], [REFR][FO4.REFR], [STAT][FO4.STAT] | NavMesh ground | REFR to non- ACTI, STAT, SCOL, TREE, DOOR, LIGH, MSTT, ADDN, ALCH, BOOK, SCRL, AMMO, ARMO, INGR, KEYM, FURN, WEAP
|     |            | [ARMA][FO4.ARMA] | Hi-res 1st person only
|     |            | [PXXX][FO4.PXXX], [REFR][FO4.REFR] | No respawn | REFR to ACTI, STAT, SCOL, TREE, DOOR, LIGH, MSTT, ALCH, BOOK, SCRL, AMMO, ARMO, INGR, KEYM, MISC, FURN, WEAP
| 31  | 0x80000000 | [REFR][FO4.REFR] | Multibound



[comment]: # (Reference links for better markdown formatting)

[WB.HeaderFlags]: https://github.com/wrye-bash/wrye-bash/blob/c79c03a3955c4f91aa79c0c50b3eafefc70169a0/Mopy/bash/brec/record_structs.py#L282

[TES4.HeaderFlags]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES4.pas#L1808

[TES5.HeaderFlags]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L4977
[TES5.TES4]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952
[TES5.ACTI]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002
[TES5.ACHR]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L5904
[TES5.ALCH]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6043
[TES5.AMMO]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6845
[TES5.ANIO]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6886
[TES5.ARMO]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6895
[TES5.CELL]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7084
[TES5.CLFM]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10378
[TES5.CONT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7283
[TES5.CSTY]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7411
[TES5.DOOR]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7605
[TES5.EYES]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7833
[TES5.FURN]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7935
[TES5.GLOB]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8025
[TES5.HDPT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8087
[TES5.IDLM]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8162
[TES5.INFO]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10466
[TES5.KEYM]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10578
[TES5.LIGH]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10642
[TES5.LSCR]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10698
[TES5.MISC]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10999
[TES5.MSTT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8134
[TES5.NAVM]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8448
[TES5.NPC_]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L11060
[TES5.PERK]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8851
[TES5.PXXX]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7009
[TES5.RACE]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12150
[TES5.REFR]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336
[TES5.REGN]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12672
[TES5.RELA]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L9994
[TES5.SHOU]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L9970
[TES5.SLGM]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8276
[TES5.STAT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883
[TES5.TACT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6043
[TES5.TREE]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12990
[TES5.WEAP]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L13204
[TES5.WRLD]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L13326

[FO3.HeaderFlags]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO3.pas#L3958

[FO4.HeaderFlags]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L6506
[FO4.TES4]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L15933
[FO4.AACT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L10765
[FO4.ACHR]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L8035
[FO4.ACTI]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L9314
[FO4.AMMO]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L9449
[FO4.ANIO]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L9484
[FO4.ARMA]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L9550
[FO4.ARMO]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L9493
[FO4.CELL]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L9722
[FO4.CLFM]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L13270
[FO4.CONT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L9928
[FO4.CSTY]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L10012
[FO4.DOOR]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L10248
[FO4.EYES]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L10558
[FO4.FURN]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L10646
[FO4.GLOB]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L10718
[FO4.HDPT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L10799
[FO4.IDLM]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L10884
[FO4.INFO]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L13371
[FO4.KEYM]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L13515
[FO4.LCTN]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L11850
[FO4.LIGH]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L13571
[FO4.LSCR]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L13644
[FO4.MISC]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L13928
[FO4.MSTT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L10853
[FO4.NAVM]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L11050
[FO4.NPC_]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L13987
[FO4.PERK]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L11498
[FO4.PXXX]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L9638
[FO4.QUST]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L14560
[FO4.RACE]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L14882
[FO4.REFR]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L15176
[FO4.REGN]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L15668
[FO4.STAT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L15867
[FO4.TACT]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas#L9379

[FNV.HeaderFlags]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFNV.pas#L4163
[FNV.LSCR]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFNV.pas#L8386