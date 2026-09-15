So you want to make a release? Just follow this handy guide.

### 1. Check, Double Check, and Check Again
Make sure *every* commit that you want included in your release has been merged into `dev`.  The best way to do this is to open
the [Issue Tracker](https://github.com/wrye-bash/wrye-bash/issues?milestone=&page=1&state=open "Issues"), select the Milestone
for your release, and ensure all Issues are closed.

You can then create a new milestone. We usually try to have three open milestones at once (the next version and the two that
will come after it).

### 2. Prepare the Repositories
**Note:** not shown is pushing your changes to the online repository, you should probably do this after every step where you make changes to the repository.

Create a `rel-*` branch. This will be where all the release specific stuff happens.  A similar process should be done in each of the repositories you will end up editing for this ([wrye-bash](https://github.com/wrye-bash/wrye-bash "wrye-bash") and [wrye-bash.github.io](https://github.com/wrye-bash/wrye-bash.github.io "wrye-bash.github.io")), except that you will need to branch off `master` for the second one, as there won't be a `dev`.

```sh
git switch dev
git switch -c rel-<version>
```

Immediately after creating the `rel-` branch, switch to `dev` and update the version number by running `scripts/bump_ver.py`.
This will automatically make the required changes and create an appropriate commit. Simply push that commit.

### 3. Make Changes to Your Release Branch
This entails quite a bit.
* Generate a change log for this release. Run `scripts/generate_changelog.py` - note that you will probably want to pass `--title` and maybe `--authors` as well.
  See `python scripts/generate_changelog.py --help` for more information.

  This will download the closed issues from github, let you edit them and then will generate three files in the `scripts/changelogs` directory:
  * `Changelog - <rel>.b64` - Base64-encoded version of the `.txt` file, automatically used by `update_wb_status.py` (near the end of this guide).
  * `Changelog - <rel>.md` - Use this for the release entry here on GitHub.
  * `Changelog - <rel>.txt` - Insert this into `Wrye Bash Version History.html`
* Update `Wrye Bash Version History.html` with the `.txt` version of the change log created above. Commit the resulting updated version history.
* Currently manual: Copy the remaining readme files from the main wrye-bash repository to the online readme repository. This will sync any changes to ensure the online readme is current up to the most recent release.
  Make sure to also copy over all images! You will also have to manually adjust the version in the footer of the two `index.html` files.

*TODO: Some more automation in the generate_changelog.py script would be nice here*

### 4. Build the Distributables
**Make sure you're on the right branch (i.e. your `rel-*` branch) when building!**

Follow the process in [Building Wrye Bash](https://github.com/wrye-bash/wrye-bash/wiki/%5Bdev%5D-Building-Wrye-Bash).
In particular, make sure you use the `--production` and `--update-taglists` parameters.
Production releases are points where we definitely want to update our local taglist copies.

Do any last-minute testing (e.g. launching and building a Bashed Patch for each game) now.

### 5. Merge Your Changes into `master` (and `dev`)

Use:

```sh
git switch master
git merge --no-ff rel-<version>
```

The commit message must detail what has been done in this release, from a technical angle.
See [17e531c2d165cda8ca1b1ee0dc5e28cf8ea9bafc](https://github.com/wrye-bash/wrye-bash/commit/17e531c2d165cda8ca1b1ee0dc5e28cf8ea9bafc) for an example of a past commit.

Note that for the readme repo it may be less commit noise to just squash your commits and merge with FF.

Merge the `rel-` branch back to dev - the changes on the release branch we always want
to keep (usually they would be just the changes in the Version History html but also
changes that do not affect the users, such as in the build script - and there
is always the chance of some last minute quick fix):

```sh
git switch dev
git merge --no-ff rel-<version>
```

Push.

### 6. Delete the `rel-*` branch:

```sh
git branch -d rel-<version>
git push --delete origin rel-<version>
```

### 7. Tag the Release
Now we need to tag the release in the repository. It's easiest to do this at the same time as uploading the packages, so make sure all the previous steps are complete and you have the archives and installer ready to go.
* Go to the repository's [Releases](https://github.com/wrye-bash/wrye-bash/releases) page.
* Click the "Draft a new release button". For the tag version field, use the format `v<version>`, like all the other tags. **Make sure that the target is the `master` branch.** For the release title, use `Wrye Bash v<version>`. 
* In the description box use the markdown (`.md`) changelog (the list of closed issues)
* Drag 'n' drop the 3 packages you generated into the box where it says to. Wait until all 3 packages are listed.
* Click the "Publish release" button.

### 8. Update the Nexus
We now need to upload the packages to the Nexus page, and update the information there as well.
You probably want to hide the Nexus page while you're doing this (use the 'Updating the mod page' reason).
On the Nexus site (only https://www.nexusmods.com/site/mods/591, the others are retired):
* Update the version number.
* Upload each of the generated packages. The build scripts should already name these correctly, but
  [[dev] What to call released builds](https://github.com/wrye-bash/wrye-bash/wiki/%5Bdev%5D-What-to-call-released-builds)
  is available as a full formal reference.
* Delete the previous release - we don't host any old releases on Nexus for reasons of *users*. Our archived versions, for
  those who really need them (e.g. upgrading from an ancient version), are hosted on GitHub.

Note: the upload may be detected by VirusTotal. If that happens, post on the [NexusMods Discord](https://discord.com/invite/nexusmods),
specifically in the `#site-help-feedback` channel. A moderator can help you unblock them.

### 9. Update the AFKMods Thread and Discord
* AFKMods link: https://www.afkmods.com/index.php?/topic/4966-wrye-bash-all-games/
  * Edit (or PM the thread starter) the OP with the updated information. Use the template you already updated in the `scripts/changelogs` directory.

* Discord link: https://discord.gg/NwWvAFR
  * Edit the post in the `#release-builds` channel, then select and copy it, and finally delete it.
  * Now, make a new post with the version edited. We do this so that the channel will show up as
    having a new message (= a new version).
  * Probably also a good idea to post a message in `#announcements` - just see some of the previous
    announcements in there.

* Reddit (optional)
  * If you don't want to bother with this, I totally understand 😅
  * If you do, just post the same highlights you'd post to the `#announcements` channel to /r/skyrimmods (see
  for instance the [315 release post](https://www.reddit.com/r/skyrimmods/comments/1wh0zzt/wrye_bash_315_is_now_available/).

### 10. Update the [wb_status](https://github.com/wrye-bash/wb_status) repo
This will make outdated Wrye Bash releases (after 311, where the update checking was added) show an update announcement.

Make sure you have a clone of the `wb_status` at the same level as your `wrye-bash` clone,
i.e. like this:

```
.
|- wb_status
|- wrye-bash
```

Then simply run `scripts/update_wb_status.py` with the version you are releasing.
This will create a commit in your `wb_status` clone. Push that commit and you are done!

### 11. Close the Milestone
Don't forget to close the milestone for the release you just cut.