WIP Trying to consolidate all the information on record header flags, since it's scattered all over the place: WB code both in `MreRecord` and in some individiual records, xEdit code, UESP.

Resources:
- [UESP](https://en.uesp.net/wiki/Oblivion_Mod:Mod_File_Format#Records)
- xEdit:
  - [TES4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES4.pas#L1808) (only location in the code)
  - [TES5](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas) - *many* locations, search for "wbRecordFlags" to find them all.
  - [FO3](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO3.pas) - haven't reviewed yet
  - [FO4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFO4.pas) - haven't reviewed yet
  - [FNV](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsFNV.pas) - haven't reviewed yet


# (TES4) Oblivion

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

Placed Reference types: PARW, PBAR, PBEA, PCON, PFLA, PGRE, PHZD, PMIS

| Bit | Hex        | Record(s) | Description       | Notes |
| --- | ---------- | --------- | ----------------- | ----- |
| 0   | 0x00000001 | TES4      | ESM (master) flag | [TES4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952)
| 1   | 0x00000002 | TES4      | Altered           | [TES4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952) Editor only?
| 2   | 0x00000004 | ARMO, AMMO, EYES, HDPT, PERK, CLFM, KEYM, MISC, WEAP | Not playable     | [AMMO](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6845), [ARMO](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6895), [EYES](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7833), [HDPT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8087), [PERK](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8851), [CLFM](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10378), [KEYM](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10578), [MISC](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10999), [WEAP](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L13204)
|     |            | STAT      | Never fades       | [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883)
|     |            | TES4      | Checked           | [TES4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952) Editor only?
| 3   | 0x00000008 | TES4      | Active            | [TES4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952) Editor only?
| 4   | 0x00000010 | TES4      | Optimized file    | [TES4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952) Editor only?
| 5   | 0x00000020 | All       | Deleted           |
|     |            | TES4      | Temp ID Owner     | [TES4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952) ?
| 6   | 0x00000040 | ACTI      | Has tree LOD      | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002)
|     |            | REGN      | Border region     | [REGN](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12672)
|     |            | STAT      | Has tree LOD      | [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883)
|     |            | REFR to DOOR | Hidden from local map | [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
|     |            | GLOB      | Constant          | [GLOB](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8025)
|     |            | RELA      | Secret            | [RELA](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L9994)
|     |            | ARMO      | Shield            | [ARMO](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6895)
| 7   | 0x00000080 | TES4      | Localized         | [TES4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952)
|     |            | Placed Ref| Turn off fire     | [Placed References](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7009)
|     |            | SHOU      | Treat spells as powers | [SHOU](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L9970)
|     |            | STAT      | Add-on LOD object | [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883)
|     |            | FURN      | Is perch          | [FURN](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7935)
| 8   | 0x00000100 | ACTI, MSTT| Must update anims | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002), [MSTT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8134)
|     |            | REFR to DOOR | Inaccessible      | [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
|     |            | REFR to LIGH | Doesn't light water | [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
|     |            | TES4      | Precalc data only | [TES4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952) ?
| 9   | 0x00000200 | ACTI, TACT, MSTT, REFR, STAT | Hidden from local map | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002), [TACT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6043), [MSTT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8134), [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883), [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336) to ACTI, STAT, TREE, FLOR
|     |            | REFR to LIGH | Casts shadows | [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
|     |            | REFR to MSTT | Motion blur | [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
|     |            | AHCR      | Starts dead       | [AHCR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L5904)
|     |            | ANIO      | Unknown 9 | [ANIO](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6886) - always present in updated records, not in Skyrim.esm
|     |            | TES4      | ESL flag | [TES4](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12952) SSE only
| 10  | 0x00000400 | LSCR      | Displays in main menu | [LSCR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10698)
|     |            | ?         | Quest item        |
|     |            | AHCR, Placed Reference, CELL   | Persistent reference | [AHCR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L5904), [Placed Reference](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7009), [CELL](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7084)
| 11  | 0x00000800 | AHCR, Placed Reference, REFR   | Initially disabled | [AHCR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L5904), [Placed Reference](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7009) [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
|     |            | STAT      | Unknown 11         | [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883) Present in Skyrim.esm but can't be set
| 12  | 0x00001000 | ?         | Ignored            |
| 13  | 0x00002000 | INFO      | Actor Changed      | [INFO](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10466)
|     |            | REFR      | Sky marker         | [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336) to ACTI, STAT, TREE, FLOR
| 14  | 0x00004000 |           |                    |
| 15  | 0x00008000 | STAT, ACTI, CONT, DOOR, FURN, MSTT, REFR, TREE | Has distant LOD    | Same as TES4 "Visible when distant"? Probably, xEdit comment as "VWD" as well. [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002), [CONT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7283), [DOOR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7605), [FURN](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7935), [MSTT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8134), [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883), [TREE](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12990), [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336) to ACTI, STAT, TREE, FLOR
| 16  | 0x00010000 | ACTI, TACT, CONT, DOOR, FURN, MSTT, LIGH | Random animation start | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002), [TACT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6043), [CONT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7283), [DOOR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7605), [FURN](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7935), [MSTT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8134), [LIGH](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10642)
|     |            | REFR      | Full LOD           | [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
|     |            | REFR to LIGH | Never fades        | [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
|     |            | STAT      | Unknown 16         | [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883) Present in Skyrim.esm but can't be set
| 17  | 0x00020000 | ACTI      | Dangerous          | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002) (Form version 17 only?)
|     |            | REFR to LIGH | Doesn't light landscape | [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
|     |            | SLGM      | Can hold NPC's soul | [SLGM](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8276)
|     |            | STAT      | Use high-detail LOD texture | [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883)
|     |            | CELL      | Off limits (interior cell?) | [CELL](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7084)
|     |            | TACT      | Radio Station      | [TACT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6043)
|     |            | LIGH      | Portal-strict      | [LIGH](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10642)
| 18  | 0x00040000 | All       | Compressed         |
| 19  | 0x00080000 | STAT, MSTT | Has currents       | [MSTT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8134), [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883)
|     |            | CELL, WRLD| Can't wait         | [CELL](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7084), [WRLD](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L13326)
|     |            | CSTY      | Allow dual wielding | [CSTY](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7411)
|     |            | RACE      | Critter?            | [RACE](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12150)
| 20  | 0x00100000 | ACTI      | Ignore object interaction | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002)
| 21  | 0x00200000 | ?         | Used in memory change form | So...runtime only? Or maybe save files? [ref](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L4977)
| 22  | 0x00400000 |           |                    |
| 23  | 0x00800000 | ACTI, DOOR, FURN, STAT| Is marker          | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002), [DOOR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7605), [FURN](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7935), [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883)
| 24  | 0x01000000 |           |                    |
| 25  | 0x02000000 | ACTI, CONT, MSTT, LIGH, STAT| Obstacle           | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002), [CONT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7283), [MSTT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8134), [LIGH](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L10642), [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883)
|     |            | REFR, AHCR | No AI Acquire      | [AHCR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L5904), [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336) to LIGH, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
| 26  | 0x04000000 | ACTI, CONT, MSTT, REFR, STAT | NavMesh filter     | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002), [CONT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7283), [MSTT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8134), [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883), [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336) (to non- LIGH, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP?)
|     |            | NAVM        | Auto generate           | [NAVM](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8448)
| 27  | 0x08000000 | ACTI, CONT, MSTT, REFR, STAT | NavMesh bounding box | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002), [CONT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7283), [MSTT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8134), [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883), [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336) (to non- LIGH, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP?)
| 28  | 0x10000000 | STAT      | Show in world map  | [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883)
|     |            | FURN      | Must exit to talk  | [FURN](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7935) - Talking furniture?
|     |            | Placed Ref, REFR| Reflected by auto water | [Placed Reference](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7009), [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
| 29  | 0x20000000 | ACTI, FURN, IDLM| Child can use      | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002), [FURN](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7935), [IDLM](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8162)
|     |            | REFR, AHCR, Placed Ref | Don't Havok settle |[AHCR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L5904), [Placed Reference](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7009), [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336) to ACTI, STAT, TREE, FLOR, CONT, DOOR, LIGH, MSTT, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP (so...all REFR?)
|     |            | ALCH      | Medicine           | [ALCH](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6043)
|     |            | NPC_      | Bleed-out override | [NPC_](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L11060)
| 30  | 0x40000000 | ACTI, CONT, MSTT, REFR, STAT| NavMesh ground     | [ACTI](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L6002), [CONT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7283), [MSTT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8134), [STAT](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12883), [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336) (to non- ACTI, STAT, TREE, FLOR, DOOR, LIGH, MSTT, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP?)
|     |            | REFR, Placed Ref| No respawn         | [Placed Reference](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L7009), [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336) to ACTI, STAT, TREE, FLOR, DOOR, LIGH, MSTT, ADDN, ALCH, SCRL, AMMO, ARMO, INGR, KEYM, MISC, SLGM, WEAP
| 31  | 0x80000000 | REFR      | Multi bound        | [REFR](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L12336)
|     |            | NAVM      | NavMesh gen cell   | [NAVM](https://github.com/TES5Edit/TES5Edit/blob/d971eb7112d8758b6327696754a61536ebb2a9d7/Core/wbDefinitionsTES5.pas#L8448)

