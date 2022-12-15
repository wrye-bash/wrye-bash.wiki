WIP Trying to consolidate all the information on record header flags, since it's scattered all over the place: WB code both in `MreRecord` and in some individiual records, xEdit code, UESP.  At the time of writing, Wrye Bash implements these in one "monolith" `Flags` class, though the plan is to pull these apart into game specific and record specific versions.

Resources:
- [UESP](https://en.uesp.net/wiki/Oblivion_Mod:Mod_File_Format#Records) - minimal information, superseded by below references
- xEdit:
  - [TES4][TES4.HeaderFlags] - reviewed
  - [TES5](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas) - reviewed: *many* locations, search for "wbRecordFlags" to find them all.
  - [FO3](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO3.pas) - reviewed
  - [FO4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas) - haven't reviewed yet
  - [FNV](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFNV.pas) - haven't reviewed yet
 - Wrye Bash: [All Flags](https://github.com/wrye-bash/wrye-bash/blob/c79c03a3955c4f91aa79c0c50b3eafefc70169a0/Mopy/bash/brec/record_structs.py#L282) (many comments appear to be pulled from xEdit comments).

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

# (TES5) Skyrim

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
|     |            | [AHCR][TES5.AHCR] | Starts dead       |
|     |            | [ANIO][TES5.ANIO] | Unknown 9         | always present in updated records, not in Skyrim.esm
|     |            | [TES4][TES5.TES4] | ESL flag          | SSE only
| 10  | 0x00000400 | [LSCR][TES5.LSCR] | Displays in main menu |
|     |            | ?                 | Quest item        |
|     |            | [AHCR][TES5.AHCR], [PXXX][TES5.PXXX], [CELL][TES5.CELL] | Persistent reference |
| 11  | 0x00000800 | [AHCR][TES5.AHCR], [PXXX][TES5.PXXX], [REFR][TES5.REFR] | Initially disabled | 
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
|     |            | [REFR][TES5.REFR], [AHCR][TES5.AHCR] | No AI Acquire      | REFR to LIGH, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
| 26  | 0x04000000 | [ACTI][TES5.ACTI], [CONT][TES5.CONT], [MSTT][TES5.MSTT], [REFR][TES5.REFR], [STAT][TES5.STAT] | NavMesh filter     | REFR to non- LIGH, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
|     |            | [NAVM][TES5.NAVM] | Auto generate     |
| 27  | 0x08000000 | [ACTI][TES5.ACTI], [CONT][TES5.CONT], [MSTT][TES5.MSTT], [REFR][TES5.REFR], [STAT][TES5.STAT] | NavMesh bounding box | REFR to non- LIGH, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
| 28  | 0x10000000 | [STAT][TES5.STAT] | Show in world map |
|     |            | [FURN][TES5.FURN] | Must exit to talk | Talking furniture?
|     |            | [PXXX][TES5.PXXX], [REFR][TES5.REFR] | Reflected by auto water |
| 29  | 0x20000000 | [ACTI][TES5.ACTI], [FURN][TES5.FURN], [IDLM][TES5.IDLM] | Child can use      |
|     |            | [REFR][TES5.REFR], [AHCR][TES5.AHCR], [PXXX][TES5.PXXX] | Don't Havok settle | REFR to ACTI, STAT, TREE, FLOR, CONT, DOOR, LIGH, MSTT, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
|     |            | [ALCH][TES5.ALCH] | Medicine          |
|     |            | [NPC_][TES5.NPC_] | Bleed-out override|
| 30  | 0x40000000 | [ACTI][TES5.ACTI], [CONT][TES5.CONT], [MSTT][TES5.MSTT], [REFR][TES5.REFR], [STAT][TES5.STAT]| NavMesh ground | REFR to non- ACTI, STAT, TREE, FLOR, DOOR, LIGH, MSTT, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
|     |            | [REFR][TES5.REFR], [PXXX][TES5.PXXX]| No respawn         | REFR to ACTI, STAT, TREE, FLOR, DOOR, LIGH, MSTT, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
| 31  | 0x80000000 | [REFR][TES5.REFR] | Multi bound       |
|     |            | [NAVM][TES5.NAVM] | NavMesh gen cell  |

# FO3 (Fallout 3)

- General header flags in [xEdit][FO3.HeaderFlags]

| Bit | Hex        | Record(s) | Description       | Notes |
| --- | ---------- | --------- | ----------------- | ----- |
| 0   | 0x00000001 | TES4      | ESM flag
| 1   | 0x00000002
| 2   | 0x00000004 | TES4      | Plugin selected   | Editor only
| 3   | 0x00000008 | TES4      | Plugin active     | Editor only
|     |            | ?         | Form cannot be saved | Runtime only - related to saves records?
| 4   | 0x00000010 | TES4      | Plugin cannot be active or selected | Editor only
|     |            | ?         | Form initialized  | Runtime only - related to loading records from saves?
| 5   | 0x00000020 | All?      | Deleted
| 6   | 0x00000040 | REGN?     | Border region     | see TES5
|     |            | ?         | Has tree LOD      | ACTI? STAT? (see TES5)
|     |            | GLOB?     | Constant          | see TES5
|     |            | REFR?     | Hidden from local map | REFR to DOOR? (see TES5)
| 7   | 0x00000080 | ?         | Turn off fire     | Placed object type? (see TES5)
| 8   | 0x00000100 | REFR?     | Inaccessible      | REFR to DOOR? (see TES5)
| 9   | 0x00000200 | REFR?     | Casts shadows     | REFR to LIGH? (see TES5)
|     |            | REFR?     | On local map      | Should this be **Hidden** from local map? REFR to ???? (see TES5)
|     |            | REFR?     | Motion blur       | REFR to ???? (see TES5)
| 10  | 0x00000400 | ?         | Quest Item
|     |            | REFR?, CELL| Persistent reference | see TES5
| 11  | 0x00000800 | ?         | Initially disabled| see TES5 - Placed object and reference types?
| 12  | 0x00001000 | ?         | Ignored
| 13  | 0x00002000 | ?         | No voice filter
| 14  | 0x00004000 | ?         | Cannot save       | Runtime only
| 15  | 0x00008000 | ?         | Visible when distant | aka Has distant LOD
| 16  | 0x00010000 | ?         | Random animation start | see TES5
|     |            | ?         | High priority LOD
| 17  | 0x00020000 | ?         | Dangerous
|     |            | CELL?     | Off limits        | Interior CELL
|     |            | TACT?     | Radio station     | See TES5
| 18  | 0x00040000 | All       | Compressed
| 19  | 0x00080000 | CELL? WRLD? | Can't wait      | See TES5
|     |            | ?         | Platform specific texture
|     |            | ?         | Dead              | Maybe ACRE/AHCR?
| 20  | 0x00100000 |
| 21  | 0x00200000 | ?         | Load started      | Runtime only? Set when beginning load from save
| 22  | 0x00400000 |
| 23  | 0x00800000 |
| 24  | 0x01000000 | ?         | Destructible      | Runtime only
| 25  | 0x02000000 | ?         | Obstacle          | see TES5
|     |            | ?         | No AI acquire     | see TES5
| 26  | 0x04000000 | ?         | NavMesh filter    | see TES5
| 27  | 0x08000000 | ?         | NavMesh bounding box | see TES5
| 28  | 0x10000000 | ?         | non Pipboy        |
|     |            | ?         | Reflected by auto water | REFR? see TES5
| 29  | 0x20000000 | ?         | Child can use     | see TES5
|     |            | ?         | Refracted by auto water
| 30  | 0x40000000 | ?         | NavMesh ground    | see TES5
| 31  | 0x80000000 | ?         | Multibound        | see TES5

[comment]: # (Reference links for better markdown formatting)

[TES4.HeaderFlags]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES4.pas#L1808

[TES5.HeaderFlags]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L4977
[TES5.TES4]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952
[TES5.ACTI]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002
[TES5.AHCR]: https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L5904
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