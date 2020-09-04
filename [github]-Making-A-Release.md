So you want to make a release? Just follow this handy guide.

### 1. Check, Double Check, and Check Again
Make sure *every* commit that you want included in your release has been merged into `dev`.  The best way to do this is to open
the [Issue Tracker](https://github.com/wrye-bash/wrye-bash/issues?milestone=&page=1&state=open "Issues"), select the Milestone
for your release, and ensure all Issues are closed.


### 2. Prepare the Repositories
**Note:** not shown is pushing your changes to the online repository, you should probably do this after every step where you make changes to the repository.

Create a `rel-*` branch. This will be where all the release specific stuff happens.  A similar process should be done in each of the repositories you will end up editing for this ([wrye-bash](https://github.com/wrye-bash/wrye-bash "wrye-bash"), [dev-tools](https://github.com/wrye-bash/dev-tools "dev-tools"), and [wrye-bash.github.io](https://github.com/wrye-bash/wrye-bash.github.io "wrye-bash.github.io")), except that you may need to branch off `master` for the others, as there won't be a `dev`.
```
git switch dev
git switch -c rel-<version>
```
Immediately after creating the `rel-` branch switch to `dev` and update the version number:
 * In `Mopy/bash/bass.py`: This changes what the program thinks is the current version (used to trigger the prompt to backup your settings) - so it essentially marks the `dev` branch as next release.
 * In `Mopy/Wrye Bash Debug.bat`: Here it's output to the console.
 * In `Mopy/bash_default.ini` and `Mopy/bash_default_russian.ini`: Do this by running `pyfiglet` (which is included in our `requirements.txt`, so should already be installed) with the `big` font. It's easiest to use by piping the output to a text file for copy/paste:
  `py -2 -m pyfiglet -f big "Bash.ini 308" > out.txt`

Commit the changes to `dev` using a commit message like `Bump Bash version to <version>`.

### 3. Make Changes to Your Release Branch
This entails quite a bit.
* Update the Taglists. Run the script `update_taglist.py` from the `scripts` folder of the main repo. This will update the `taglist.yaml` files in the `Mopy\Bash Patches\<Game Name>\` folders.
* Generate a change log for this release.  Use the script `generate_changelog` in https://github.com/wrye-bash/dev-tools.  This will download the closed issues from github (the milestone for the current release must
be still open) and let you edit them and then will generate three files in the `ChangeLogs` directory, 
  * `Changelog - <rel>.bbcode.txt` - This you will use for updating the Nexus and Bethesda Forums posts.
  * `Changelog - <rel>.md` - This you will use for the release entry here on GitHub.
  * `Changelog - <rel>.txt` - This is what will be inserted into `Wrye Bash Version History.html`
* Update `Wrye Bash Version History.html` with this change log - use the `generate_version_history` script in https://github.com/wrye-bash/dev-tools. The script should copy this file in the [Online Readme](https://github.com/wrye-bash/wrye-bash.github.io "Online Readme") repository, provided you cloned it in the same root dir as the dev-tools repo. Otherwise update manually. Commit the resulting updated version history.
* Currently manual: Copy the remaining readme files from the main wrye-bash repository to the online readme repository.  This will sync any changes to ensure the online readme is current up to the most recent release.

### 4. Merge Your Changes into `master` (and `dev`)

Use:
```
git switch master
git merge --no-ff release-<version>
```
The commit message must detail what has been done in this release, from a technical angle and mention the Python
version you build with.

Note that for the dev-tools/readme repo it may be less commit noise to just squash your commits and merge with FF.

Merge the `rel-` branch back to dev - the changes on the release branch we always want
to keep (usually they would be just the changes in the Version History html but also
changes that do not affect the users, such as in the build script - and there
is always the chance of some last minute quick fix).

Push.

### 5. Build the Distributables
Before the actual building, update the `taglist.yaml` files for all supported games by running `path/to/python.exe scripts/update_taglist.py`. After, follow the process in [Building Wrye Bash](https://github.com/wrye-bash/wrye-bash/wiki/%5Bdev%5D-Building-Wrye-Bash).

### 6. Delete the `rel-*` branch:

```
git branch -d rel-<version>
git push origin :rel-<version>
```


### 7. Tag the Release
Now we need to tag the release in the repository. It's easiest to do this at the same time as uploading the packages, so make sure all the previous steps are complete and you have the archives and installer ready to go.
* Go to the repository's [Releases](https://github.com/wrye-bash/wrye-bash/releases) page.
* Click the "Draft a new release button". For the tag version field, use something of the format `v<version>`, like all the other tags. Make sure that the target is the `master` branch. For the release title, use `Wrye Bash v<version>`. 
* In the description box use the markdown changelog from dev-tools (the list of closed issues)
* Drag 'n' drop the 3 packages you generated into the box where it says to. Wait until all 3 packages are listed.
* Click the "Publish release" button. The page will refresh - copy the URL.


### 8. Update the Nexus
We now need to upload the packages to the Nexus pages, and update the information there as well.  On the Nexus site for each game:
* Update the version number.
* Update the Skyrim/Oblivion/etc Nexus Description pages in [dev-tools](https://github.com/wrye-bash/dev-tools "dev-tools") with the new change log and version using `generate_nexus_description` script, then copy the updated descriptions to
Nexus. Be sure to preview the changes here, as the Nexus webpage likes to drop off the ending list item elements `[/*]` between pasting and switching to preview mode.  It may take multiple switching between preview and bbcode mode to correct all the instances of this.
* **NOTE:** The Nexus's new automatic virus scanning likes to flag the Installer as a virus.  When that happens, changes to the page get locked until their staff can review the files.  Make all *other* changes prior to uploading the Installer version.
* Upload each of the generated packages.  Follow this naming convention for the `File name` field.  
 **Installer:** `Wrye Bash <version> - Installer`  
 **Standalone:** `Wrye Bash <version> - Standalone Executable`  
 **Source:** `Wrye Bash <version> - Python Source`  
 Where `<version>` is the version, but replace any periods with an underscore .  So `304.4` would be `304_4`.
* **Situational:** From time to time clean out the `Old version` category of files.  You may want to discuss with other developers how far back is safe to prune.  In practice, any version we're not supporting should not be on a Nexus site.
* Change the previous released files' category from `Main file` to `Old version`


### 9. Update the BethSoft Forums

For each of Bash's threads:
* Update `dev-tools/scripts.values.ini` with the current and previous thread numbers.  This information is used by `generate_first_posts`.
* Update the Skyrim/Oblivion/etc first posts with the new change log and version in the [dev-tools](https://github.com/wrye-bash/dev-tools "dev-tools") repository using `generate_first_posts` script.
* Make a post announcing the release, with a link to the game's applicable Nexus site, as well as the release URL from github.
* Edit (or PM the thread starter) the OP with the updated information.  Use the template you already updated in the [dev-tools](https://github.com/wrye-bash/dev-tools "dev-tools") repository.
* Regenerate the second post running the `generate_second_posts` script from [dev-tools](https://github.com/wrye-bash/dev-tools "dev-tools").  Edit (or PM the authors of those posts) to update with the newly generated second post.