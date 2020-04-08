## What is this?
'Tweak Pooling' is the new PBash implementation of tweaks in 307. It's
faster, cleaner, and makes adding new tweaks much easier. The only main
downside it (currently) has is that it doesn't work with tweaks that
target 'complex' records (i.e. CELL, DIAL, and WRLD).

If I had to summarize what tweak pooling does in a sentence or two, I'd
say 'It no longer treats tweaks as mini-patchers, and instead provides
a simpler, but more restrictive API for them. By doing that, it is able
to execute them much more quickly.'.

We're going to look at the 'Redguard FGTS Patcher' as an example,
because it's a very simple tweak, but the concepts are universal and
will translate to pretty much every single tweak.

## The 'Redguard FGTS Patcher' tweak
Its tooltip states this:
> Nulls FGTS of all Redguard NPCs - for compatibility with Better Redguards.

Looking at `MreRace` for Oblivion, [`FGTS` is defined like this](https://github.com/wrye-bash/wrye-bash/blob/d427addf80a4dac2bd0933b904078ee1fa305fd7/Mopy/bash/game/oblivion/records.py#L1237):

```python
MelBase('FGTS','fgts_p'), ####FaceGen Texture-Symmetric
```

It has the same name [for CBash as well](https://github.com/wrye-bash/wrye-bash/blob/d427addf80a4dac2bd0933b904078ee1fa305fd7/Mopy/bash/cint.py#L13322):

```python
fgts_p = CBashUINT8ARRAY(108, 200)
```

So all the tweak has to do is find the last override of every `NPC_`
record that has a 'Redguard' race assigned, make a copy of it in the
BP, and set the attribute `fgts_p` to `200 * b'\x00'`.

## The old implementation
Previously, each tweak would basically act like a regular patcher.
They each had a `scanModFile` method and a `buildPatch` method.
`scanModFile` was responsible for making copies in the BP of all
records that the tweak is interested in, while `buildPatch` iterated
over all records in the BP (limited to the `tweak_read_classes` that
the tweak asked for) and was able to do whatever it wanted to them.

Regarding our example, its `scanModFile` method was inherited from
`BasalNPCTweaker`, and looked like this:

```python
def scanModFile(self,modFile,progress,patchFile):    
    mapper = modFile.getLongMapper()
    patchRecords = patchFile.NPC_
    for record in modFile.NPC_.getActiveRecords():
        record = record.getTypeCopy(mapper)
        patchRecords.setRecord(record)
```

Basically, this is saying, 'iterate over all `NPC_` records in
every plugin file that the BP is looking at, then store a copy
of each record in the BP'.

Its `buildPatch` method was defined in `RedguardNPCPatcher` and
looked like this:

```python
def buildPatch(self,log,progress,patchFile):
    """Edits patch file as desired. Will write to log."""
    count = Counter()
    keep = patchFile.getKeeper()
    for record in patchFile.NPC_.records:
        if not record.race: continue
        if record.race[1] == 0x00d43:
            record.fgts_p = '\x00'*200
            keep(record.fid)
            count[record.fid[0]] += 1
    self._patchLog(log,count)
```

We iterate over all `NPC_` records in the BP, and check these two
conditions:

```python
if not record.race: continue
if record.race[1] == 0x00d43:
```

So the NPC must have a race, and its object ID must match Oblivion's
redguard race FormID, otherwise we do not change the record and won't
call `keep()` on its FormID, which means that the BP will not keep
the copy when writing out (see [[dev] PBash Patching Procedure](/wrye-bash/wrye-bash/wiki/%5Bdev%5D-PBash-Patching-Procedure)
if you are unfamiliar with how PBash operates).

## The new implementation
While the level of freedom provided by the previous implementation
could allow for complex things to be implemented, none of the
tweaks make use of it. In fact, almost all of them follow the exact
same pattern:

- `scanModFile`: Iterate over all records of the record type(s) the
tweak is interested in and make copies (sometimes checking a
condition here to avoid making too many copies).
- `buildPatch`: Iterate over all the copies on the BP and check if
the record is going to be changed by the tweak. If so, make the
change, call `keep()` on it, and increase the counter we'll use to
display what we tweaked in the patch log.

Our example tweak looks like this with tweak pooling (WIP, it doesn't
actually look like this on the pushed branch yet, only on my local,
heavily broken copy. On the pushed branch, the `tweak_record` code is
instead still duplicated in all the `buildPatch`/`apply` overrides,
so just look there for now):

```python
class RedguardNPCPatcher(ARedguardNPCPatcher,BasalNPCTweaker):
    _redguard_fid = (GPath(u'Oblivion.esm'), 0x00000D43)
```

That's it. Wait, where did all the code go? Well, the tweak-specific
logic was the exact same between PBash and CBash, so it got moved
into `ARedguardNPCPatcher`:

```python
class ARedguardNPCPatcher(_AActorTweak):
    """Changes all Redguard NPCs texture symmetry for Better Redguard
    Compatibility."""
    tweak_name = _(u'Redguard FGTS Patcher')
    tweak_tip = _(u'Nulls FGTS of all Redguard NPCs - for compatibility with '
                  u'Better Redguards.')
    _redguard_fid = None # override in implementations

    def __init__(self):
        super(ARedguardNPCPatcher, self).__init__(u'RedguardFGTSPatcher',
            (u'1.0', u'1.0'))
        self.logHeader = u'=== ' + _(u'Redguard FGTS Patcher')
        self.logMsg = u'* ' + _(u'Redguard NPCs Tweaked: %d')

    def wants_record(self, record):
        # Only affect NPCs with the redguard race
        return (record.race == self.__class__._redguard_fid and
                record.fgts_p != b'\x00' * 200)

    def tweak_record(self, record):
        record.fgtps_p = b'\x00' * 200
```

You can see us express exactly what we want to do here: If `wants_record`
is True for a record R, we want to later get a `tweak_record` call on R
as well. Inside `tweak_record` is where we make the changes to a BP copy
of the record.

But how is this implemented? And why is it sometimes 3x faster than the
old implementation? Let's look at `MultiTweaker` next.

## Implementation details
The first method to look at is `MultiTweaker.iniData`. This is called
early on during the BP procedure (again, see the PBash link above) and
just does some preprocessing on the tweaks for later:

```python
def initData(self,progress):
    # Build up a dict ordering tweaks by the record signatures they're
    # interested in and whether or not they can be pooled
    self._tweak_dict = t_dict = defaultdict(lambda: ([], []))
    for tweak in self.enabled_tweaks: # type: MultiTweakItem
        for read_sig in tweak.getReadClasses():
            t_dict[read_sig][tweak.supports_pooling].append(tweak)
```

`supports_pooling`? That's new. Let's ctrl-click on it:

```python
class MultiTweakItem(AMultiTweakItem):
    # If True, do not call tweak_scan_file and pool the records this tweak
    # wants together with other tweaks so that we can do one big record copy
    # instead of a bunch of small ones. More elegant and *much* faster, but
    # only works for tweaks that target 'simple' record types (basically
    # anything but CELL, DIAL and WRLD). See the wiki page '[dev] Tweak
    # Pooling' for a detailed overview of its implementation.
    supports_pooling = True
```

Huh, interesting wiki page mentioned there :)

So it works around the limitation we mentioned at the start. Let's get
distracted even further, and check if any tweaks are setting it to False:

```python
class AssortedTweak_FogFix(AAssortedTweak_FogFix, _AssortPTweak):
    supports_pooling = False

    # --snip--

    def tweak_scan_file(self, mod_file, patch_file):
        if b'CELL' not in mod_file.tops: return
        should_add_cell = self.wants_record
        add_cell = patch_file.CELL.setCell
        for cell_block in mod_file.CELL.cellBlocks:
            curr_cell = cell_block.cell
            if should_add_cell(curr_cell):
                add_cell(curr_cell)
```

That's what I talked about at the start. If a tweak operates on
`CELL`, `DIAL` or `WLRD` (which, thankfully, only one PBash tweak
does), then pooling doesn't work (we'll see why in a second). A
separate method, named `tweak_scan_file` to distinguish it from
`scanModFile`, is available for the *one* tweak that needs it
right now.

Anyway, back to `MultiTweaker`. So we've arranged our tweaks into
a convenient dictionary. Let's get to the meat of the implementation,
`MultiTweaker.scanModFile`:

```python
def scanModFile(self,modFile,progress):
    rec_pool = defaultdict(set)
    common_tops = set(modFile.tops) & set(self._tweak_dict)
    for curr_top in common_tops:
        top_dict = self._tweak_dict[curr_top]
        # Need to give other tweaks a chance to do work first
        for o_tweak in top_dict[False]:
            o_tweak.tweak_scan_file(modFile, self.patchFile)
        # Now we can collect all records that poolable tweaks are
        # interested in
        pool_record = rec_pool[curr_top].add
        poolable_tweaks = top_dict[True]
        if not poolable_tweaks: continue # likely complex type, e.g. CELL
        for record in modFile.tops[curr_top].getActiveRecords():
            for p_tweak in poolable_tweaks: # type: MultiTweakItem
                if p_tweak.wants_record(record):
                    pool_record(record)
                    break # Exit as soon as a tweak is interested
    # Finally, copy all pooled records in one fell swoop
    for rec_sig, pooled_records in rec_pool.iteritems():
        if pooled_records: # only copy if we could pool
            getattr(self.patchFile, unicode(
                rec_sig, u'ascii')).copy_records(pooled_records)
```

So the fabled 'record pool' is... a `defaultdict(set)`. A bit
underwhelming if you ask me. Anyway, we next determine a set of
record types that occur in both the plugin we're scanning and in
at least one tweak. We then iterate over these record types and
`give other tweaks a chance to do work first` by calling
`tweak_scan_file` on every non-poolable tweak.

With the ugliness out of the way, let's move on to the neat part.
Disregard the inlines, the interesting part is this:

```python
poolable_tweaks = top_dict[True]
if not poolable_tweaks: continue # likely complex type, e.g. CELL
for record in modFile.tops[curr_top].getActiveRecords():
    for p_tweak in poolable_tweaks: # type: MultiTweakItem
        if p_tweak.wants_record(record):
            pool_record(record)
            break # Exit as soon as a tweak is interested
```

*This* is why it's so much faster than the previous implementation.
We only make *one* copy per record, and only if at least one tweak
says that it can actually change something about the record.
Previously, if two tweaks wanted to change something about a record,
they'd both have to make copies. Plus, quite a few tweaks just made
copies of *every* record. In fact, our redguard tweaker was one of
those! Recall its inherited `scanModFile`:

```python
def scanModFile(self,modFile,progress,patchFile):    
    mapper = modFile.getLongMapper()
    patchRecords = patchFile.NPC_
    for record in modFile.NPC_.getActiveRecords():
        record = record.getTypeCopy(mapper)
        patchRecords.setRecord(record)
```

It made copies of every `NPC_` record, even if they were Argonians,
Nords or sentient robots!

The last few lines are responsible for copying the records that at
least one tweak was interested in. One final note on this nonsense:

```python
getattr(self.patchFile, unicode(
    rec_sig, u'ascii')).copy_records(pooled_records)
```

We need to use `getattr` to create the `GRUP` if it doesn't already
exist in the BP (see `ModFile.__getattr__`. Or don't, it's not exactly
pretty in there). The `unicode` part is necessary because py3 doesn't
allow calling `getattr` with bytestrings, which record types are.
There is most definitely a better way to do this, but for now...

These last few lines also explain why we can't pool `CELL` etc. right
now: they simply don't have the `copy_records` API, since it relies on
`setRecord`, which only `MobObjects` has. This could definitely be
fixed with some effort, but for now it's a reasonable limitation since
there's only a single tweak that is affected.

Let's move on to the last part (WIP, this is again only on my local
copy. The pushed branch just blindly calls `buildPatch` on everything),
`buildPatch`:

```python
def buildPatch(self,log,progress):
    """Applies individual tweaks."""
    if not self.isActive: return
    log.setHeader(u'= ' + self._patcher_name, True)
    for tweak in self.enabled_tweaks: # type: MultiTweakItem
        tweak.prepare_for_tweaking(self.patchFile)
    common_tops = set(self.patchFile.tops) & set(self._tweak_dict)
    keep = self.patchFile.getKeeper()
    tweak_counter = defaultdict(Counter)
    for curr_top in common_tops:
        top_dict = self._tweak_dict[curr_top]
        # Need to give other tweaks a chance to do work first
        for o_tweak in top_dict[False]:
            o_tweak.tweak_build_patch(log, progress)
        poolable_tweaks = top_dict[True]
        if not poolable_tweaks: continue  # likely complex type, e.g. CELL
        for record in self.patchFile.tops[curr_top].getActiveRecords():
            for p_tweak in poolable_tweaks:  # type: MultiTweakItem
                # Check if this tweak can actually change the record - just
                # relying on the check in scanModFile is *not* enough.
                # After all, another tweak or patcher could have made a
                # copy of an entirely unrelated record that *it* was
                # interested in that just happened to have the same record
                # type
                if p_tweak.wants_record(record):
                    # Give the tweak a chance to do its work, and remember
                    # that we now want to keep the record. Note that we
                    # can't break early here, because more than one tweak
                    # may want to touch this record
                    p_tweak.tweak_record(record)
                    keep(record)
                    tweak_counter[p_tweak][record.fid[0]] += 1
    # Finally, give each poolable tweak a chance to log its results. We
    # don't need to worry about other tweaks, as those must handle their
    # logging entirely within tweak_build_patch.
    for p_tweak in self.enabled_tweaks:
        if p_tweak.supports_pooling:
            p_tweak.tweak_log(log, tweak_counter[p_tweak])
```

This should be pretty easily understandable: It basically mirrors
the `buildPatch` pattern we saw in every single tweak. The comments
explain some intricacies, and we end with a call to each tweak's log
method (which has been renamed and made public so that we can call
it from here).

This is still not final yet, especially wonky parts are the
`prepare_for_tweaking` method as well as the lazy caching I introduced
to make some nasty tweaks fit this new pattern. Also, some tweaks
still duplicate work inside `wants_record` and `tweak_record`, that
part will be tackled before tweak pooling is fully merged.