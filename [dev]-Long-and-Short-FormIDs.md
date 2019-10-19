*Taken and adapted from CBash's [Common.h](https://github.com/wrye-bash/CBash/blob/b5fc54fc8c0641f37bff355e6523aa72fcded364/src/Common.h#L228). Note that parts may be outdated with the advent of ESLs, but it's still a great explanation of Long FormIDs vs Short FormIDs.*

## Intro

In order to identify a record across mods, two pieces of info are needed:
 1) The originating mod.
 2) A unique identifier within the mod.

As long as those two requirements are met, the implementation details don't matter.
In practice, there are two different implementations in use:
 1) (Short) FormIDs (used by the game engine, xEdit, etc.)
 2) Long FormIDs (used by Wrye Bash and therefore used in cint)

## Short FormIDs (also just called FormIDs)

A formID is composed of two parts, the modIndex and the objectID.
 The modIndex identifies the originating mod and the objectID identifies the record within that mod.
 The modIndex is a uint8_t index, and the objectID is a UINT24.
 They are combined into a single uint32_t where 0xFF000000 is the modIndex and the objectID is 0x00FFFFFF.
 I.E. a modIndex of 0x01 and an objectID of 0x00084F would result in the formID 0x0100084F.
 Considering that Oblivion.esm alone has over a million records,
  and that each record may reference multiple other records, this is both a fast and low memory method.

 There are a couple problems though:
  1) A modIndex can only use 0-255, but there are several orders of magnitudes more mods.
     Inevitably, mods will end up using the same modIndex value.
  2) A modIndex can't directly identify a mod; mods are named, not numbered.

 Bethesda solves these issues by:
  1) Limiting mods to 254 (255 is reserved)
  2) Translating a mod name to a unique modIndex value.
 The implementation details of these fixes differs depending on whether the record is on disk or in memory.

 If the record is on disk (being read/written):
  1) There is an array of mod names in the TES4 record termed the masters. It is signed with "MAST".
     Whenever a record from another mod is added to a mod,
      its originating mod name is added to this array if not already present.
     This array is limited to 254 entries. Therefore a mod is unable to have more than 254 masters.
  2) The modIndex identifies the array index of the originating mod's name.
     If the modIndex is greater than the array size (up to 255), it identifies that mod as the source.

  For example, if an esp named "Test.esp" uses records from "Oblivion.esm", "OOO.esm", and "COBL.esm",
   it will have these names in the MAST chunk of its TES4 record. A record with the formID 0x0100084F
   has a modIndex of 1, and an objectID of 0x84F. The modIndex is used to access the master array
   resulting in "OOO.esm". The record is thus identified as originating from "OOO.esm" with the unique
   identifier of 0x84F. Similarly, 0x0000084F is a completely different record that originates from
   "Oblivion.esm". On the other hand, 0x0300084F, 0x0400084F, and 0xFF00084F all refer to the same
   record that originates from "Test.esp". Although they have different modIndex values, they are all
   greater than the master array length. For the majority of formIDs originating within a mod, the
   modIndex will be equal to the size of the master array, but not always.

 If the record is in memory:
  1) The number of active mods is limited to 254 (255 is used for the save file).
     These mods are arranged into a load order based primarily on the modified time of each mod, with
      esm mods sorting before esp mods.
  2) The modIndex identifies the load order index of the mod. If the load order changes, the modIndex of a given
      record will change to reflect this.

  For example, if the mods "Test.esp", "Oblivion.esm", "OOO.esm", and "COBL.esm" are active, they may
   be sorted into a load order "Oblivion.esm", "COBL.esm", "OOO.esm", and "Test.esp". A record with the
   formID 0x0100084F has a modIndex of 1, and an objectID of 0x84F. The modIndex is used to access the
   load order array resulting in "COBL.esm". The record is thus identified as originating from "COBL.esm"
   with the unique identifier of 0x84F. Similarly, 0x0000084F is a completely different record that
   originates from "Oblivion.esm", 0x0200084F comes from "OOO.esm", 0x0300084F comes from "Test.esp", and
   0xFF00084F comes from the savegame.

 Notice that the formID 0x0100084F in the above examples identifies two completely different records based on
  whether the record is on disk or in memory. The game engine has to be able to convert between the disk
  representation and the in memory representation. This is known as resolving the formID. It occurs every time
  the game engine is started, the Construction Set (CS) opens a mod, and when the CS saves a mod. Almost every
  record has to have its formID resolved as well as every formID that record happens to reference.
  (To complicate matters, some records are identified by their editorID instead of their formID, and any formID
  with an objectID <= 0x800 doesn't use the modIndex at all. Instead, they're considered to belong to the
  engine itself.)

  The key to doing this lays in the fact that in both cases, the modIndex can be used to get a mod's name.
   On disk, the modIndex directly references a name in the master array, and in memory, it references a mod at
   a given load order, and the engine knows the name of that mod.

  So, the on disk modIndex maps to a mod name which maps to the in memory modIndex.

  Combining the two previous examples, the on disk formID 0x0100084F in mod "Test.esp" refers to
   ("OOO.esm", 0x84F). The load order is "Oblivion.esm", "COBL.esm", "OOO.esm", and "Test.esp". The engine
   finds a match between "OOO.esm" and the mod name at load order position 0x02, so the in memory modIndex
   becomes 0x02, and the formID is 0x0200084F. "Oblivion.esm" has no masters, so the on disk formID 0x0100084F
   in mod "Oblivion.esm" refers to ("Oblivion.esm", 0x84F). The engine finds a match between
   "Oblivion.esm" and the mod name at load order position 0x00, so the modIndex becomes 0x00,
   and the in memory formID is 0x0000084F.

  When the CS saves a mod to disk, this process is essentially reversed. Given a new mod being saved
   to "SaveTest.esp" with the same load order as above, the in memory formID 0x0200084F refers to the mod at
   load order position 0x02 which has the name "OOO.esm". If "OOO.esm" is found at position 0x00 in
   the mod's masters, so the on disk formID becomes 0x0000084F.

## Long FormIDs

 Instead of directly working with formIDs, Wrye Bash uses a concept it calls long formIDs.
  Rather than going from on disk modIndex to mod name to in memory modIndex, long formIDs stop at the mod name.
  So the long formID is always just one step away from becoming either an on disk formID or in memory formID.

  For example, using the same example setup as before, the on disk formID 0x0100084F in mod
   "Test.esp" refers to ("OOO.esm", 0x84F), so the long formID is just that, ("OOO.esm", 0x84F).
   When converting ("OOO.esm", 0x84F) back to the on disk formID, if "OOO.esm" is found at position 0x00
   in the mod's masters, the on disk formID becomes 0x0000084F.

## Pros and Cons

 Each approach satisfies the conditions to uniquely identify a record, but they have their own pros and cons.

  FormID Pros:
   1) A uint32_t uses much less memory than a string and uint32_t.
   2) It is much faster to load a uint32_t than a string and uint32_t.
   3) Comparing uint32_t's is much faster than case insensitive comparing a string and a uint32_t.

  FormID Cons:
   1) The resolution process is a bit involved.
   2) Depending on implementation, resolving a formID can be very slow.
      The naive approach is to case insensitively search through the load order and/or masters every time a
       formID is resolved.
   3) Neither the on disk formID nor the in memory formID is stable. On disk formID 0x0100084F may refer to
       ("OOO.esm", 0x84F) at one point in time, and ("COBL.esm", 0x84F) at some other time. It all depends on
       whether the masters were changed. In memory formID 0x0100084F may refer to ("COBL.esm", 0x84F)
       at one point in time, and ("Test.esp", 0x84F) at some other time. It all depends on whether the load order
       was changed. It isn't trivial to match records across two different load orders.
   4) A human can't simply look at the formID and know where the record originates.
   5) Limited to 255 mods.

  Long formID Pros:
   1) A long formID is stable. It doesn't matter what the load order is, nor what the mod masters are.
      ("OOO.esm", 0x84F) always refers to the record in "OOO.esm" with the objectID 0x84F. This makes it
      extremely trivial to match records despite differing load orders. This allows actions such as
      importing data from a text file or from a mod file not in the load order.
   2) The resolution process is simpler.
   3) The originating mod of a record becomes extremely obvious.
   4) It can handle any number of mods - these just worked (TM) with the advent of ESLs.

  Long formID Cons:
   1) Uses much more memory than a formID.
   2) Takes much more time to process than a formID.
   3) Have to work with a "non-standard" format, and deal with conversions when needed.

## CBash and FormIDs

CBash uses the formID internally, but defaults to the long formID in its Python interface.
 This involves extra work, but allows Python to work with a stable record identifier while
  preserving the speed and memory savings internally by using formIDs.

CBash is heavily optimized for speedy formID resolution. Since there is a maximum of 255
 possible masters per mod, and a similar limit on the number of mods in a given load order,
 CBash can precompute all possible on disk modIndex to in memory modIndex matches. These
 are stored in a fixed size array, so that resolving a formID is a simple matter of
 selecting the appropriate resolution table, and using the given modIndex as the index.
 CBash uses the terminology "expand" when resolving an on disk formID to an in memory formID,
 and "collapse" when resolving an in memory formID to an on disk formID.