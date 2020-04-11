## Short summary of how the PBash version of the BP building process works:

1. The user clicks `Build Patch`
2. `PatchDialog.PatchExecute` is called. This is the central method.
3. It calls `init_patchers_data`, which calls `initData` on each patcher.
4. Now it differs from patcher to patcher. Some use `initData` to read a lot
 of mod files to gather information, some don't use it at all (because they
 don't need it).
5. Next, `PatchExecute` calls `initFactories`. This asks every patcher,
 'hey, which record types do you actually need to read and write?'.
 Specifically, `getReadClasses()` and `getWriteClasses()` are called on each
 patcher.
6. Every patcher answers, and we make a union of the results.
7. Next, `PatchExecute` calls `scanLoadMods`. This loads every file in the
 load order, skipping all record types that no patcher wanted. Most patchers
 stick every record they could potentially patch into the BP at this point
 (you'll see why in a bit).
8. This is where the BP merges mods, resolves aliases, applies `Filter` and
 `IIM` tags, etc.
9. Then, it passes the loaded `ModFile` instances to the patchers (via
 `scanModFile`), and they read the information they're interested in
 from those files.
10. Next, `PatchExecute` calls `buildPatch`. This calls `buildPatch` on
 each patcher. The name is quite misleading, this is where the actual patcher
 logic happens.
11. Each patcher uses the information it has gathered in the previous stage to
 do its importing, merging, tweaking, whatever. They operate on the records
 that were placed in the BP in step 7 here - meaning that different patcher's
 changes merge together automatically! That's the reason patchers add every
 record they could patch to the BP.
12. The BP would be *gigantic* if we kept all those records. So the patchers
 make `keepers` - whenever they change a record, they grab such a keeper and
 pass the record's `fid` (that's Wrye Bash's name for FormIDs) to it.
13. Finally, `PatchExecute` calls `_save_pbash`. This writes out the finished
 BP, *but* only the records which were passed to a keeper in stage 12.

I skipped over a whole ton of complexity - long fids vs short fids, mappers,
 swappers, the interaction with records code, and obviously CBash