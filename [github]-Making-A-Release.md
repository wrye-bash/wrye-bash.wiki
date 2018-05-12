So you want to make a release? Just follow this handy guide.


### 1. Setup Your Python Environment
It's very important that you build everything with the correct Python version and dependencies installed,
otherwise the Standalone will not be built with what we recommend running the source version on. In addition to the Python dependencies required to run Wrye Bash:
* Ensure you're running the 32-bit Python 2.7.8+
* Install py2exe.
[Grab the 32-bit one](http://sourceforge.net/projects/py2exe/files/py2exe/0.6.9/py2exe-0.6.9.win32-py2.7.exe/download "py2exe"),
you need it to create the Standalone.  If the last time you made a release was before version 305, you'll need to re-run this
installer to restore a file we used to modify.
* Install [NSIS 3.0](http://nsis.sourceforge.net/Download "NSIS").  You need this to create the Installer.
* Install [Inetc](http://nsis.sourceforge.net/Inetc_plug-in "Inetc").  This is a plugin for NSIS that is needed to download the
Python installer.  To install, the unicode `inetc.dll` should be placed in your `NSIS\Plugins\x86-unicode` directory.  You may
also place the ansi `inetc.dll` in your `NSIS\Plugins\x86-ansi` directory if you wish.
* Install [PyGithub](https://github.com/jacquev6/PyGithub "PyGithub").  This one you'll need to generate the second posts (the
bugs/enhancements lists).  The easiest way to install this is with pip (`pip install pygithub`). <UDUN: Couple more instructions here : I dropped C:_\Python27\Lib\ directory - module downloaded from https://github.com/jacquev6/PyGithub/releases/tag/v1.23.0>
* Install [GitPython](https://pypi.python.org/pypi/GitPython/).  Again the easiest way to install is via pip
(`pip install gitpython`) on windows:

        >c:\Python27\python.exe -m pip install gitpython

  This library is used to ensure only the repository files get included in the distributable packages.
* install latest [scandir](https://pypi.python.org/pypi/scandir) - see [this](https://github.com/wrye-bash/wrye-bash/issues/371#issuecomment-327755484) for dependencies.

### Update the loot API
If the loot API was updated without any breaking changes it can in theory be updated by copying to new `loot_api.dll` and `loot_apy.pyd` files into the `Mopy` folder, overwriting the old ones. It is better, however, to also update the `install_loot_api.py` script found in the `scripts` folder. Assuming you use PyCharm:
1. Copy the new `loot_api.dll` and `loot_apy.pyd` files into the `Mopy` folder.
2. We need to find out the new loot API Wrappers version and revision. Open a Python Console and run
   ```
   >>> import sys
   >>> sys.path.append('Mopy')
   >>> import loot_api
   >>> loot_api.WrapperVersion.string()
   u'3.0.0'
   >>> loot_api.WrapperVersion.revision
   u'1275a11'
   ```
3. Edit `scripts\install_loot_api.py` updating the variables `lootApiWrapperVersion` and `lootApiWrapperRevision` at the top of the file to the new values.
4. Delete `loot_api.dll` and `loot_apy.pyd` from the `Mopy` folder.
5. Run `scripts\install_loot_api.py`. If everything worked it will have downloaded the correct loot API version into the `Mopy` folder. Now every Dev can update the loot api version by deleting those two files and running the script.
6. Commit the changes.

You must additionally update the `taglist.yaml` files for all supported games by running `scripts/mktaglist.py`

### 2. Check, Double Check, and Check Again
Make sure *every* commit that you want included in your release has been merged into `dev`.  The best way to do this is to open
the [Issue Tracker](https://github.com/wrye-bash/wrye-bash/issues?milestone=&page=1&state=open "Issues"), select the Milestone
for your release, and ensure all Issues are closed.


### 3. Prepare the Repositories
**Note:** not shown is pushing your changes to the online repository, you should probably do this after every step where you make changes to the repository.

Create a `rel-*` branch. This will be where all the release specific stuff happens.  A similar process should be done in each of the repositories you will end up editing for this ([wrye-bash](https://github.com/wrye-bash/wrye-bash "wrye-bash"), [meta](https://github.com/wrye-bash/meta "meta"), and [wrye-bash.github.io](https://github.com/wrye-bash/wrye-bash.github.io "wrye-bash.github.io")), except that you may need to branch off `master` for the others, as there won't be a `dev`.
```
git checkout dev
git checkout -b rel-<version>
```
Immediately after creating the `rel-` branch checkout `dev` and update the version number:
 * In `Mopy/bash/bass.py`: This changes what the program thinks is the current version (used to trigger the prompt to backup your settings) - so it essentially marks the `dev` branch as next release.
 * In `Mopy/Wrye Bash Debug.bat`: Here it's output to the console.
 * In `Mopy/bash_default.ini` and `Mopy/bash_default_russian.ini`: Do this by running `scripts/mkiniheader.py` with the new version number.  It's easiest to use by piping the output to a text file for copy/paste:  
  `wrye-bash\scripts> mkiniheader.py 305 > out.txt`  

Commit the changes in `dev`.

### 4. Make Changes to Your Release Branch
This entails quite a bit.
* Update the Taglists. Run the script `mktaglist.py` from the `scripts` folder of the main repo. This will update the `taglist.yaml` files is the `Mopy\Bash Patches\<Game Name>\` folders.
* Generate a change log for this release.  Use the script `generate_changelog` in https://github.com/wrye-bash/meta.  This will download the closed issues from github (the milestone for the current release must
be still open) and let you edit them and then will generate three files in the `ChangeLogs` directory, 
  * `Changelog - <rel>.bbcode.txt` - This you will use for updating the Nexus and Bethesda Forums posts.
  * `Changelog - <rel>.markdown` - This you will use for the release entry here on GitHub.
  * `Changelog - <rel>.txt` - This is what will be inserted into `Wrye Bash Version History.html`
* Update `Wrye Bash Version History.html` with this change log - use the `generate_version_history` script in https://github.com/wrye-bash/meta. The script should copy this file in the [Online Readme](https://github.com/wrye-bash/wrye-bash.github.io "Online Readme") repository, provided you cloned it in the same root dir as the meta repo. Otherwise update manually.
* Currently manual: Copy the remaining readme files from the main wrye-bash repository to the online readme repository.  This will sync any changes to ensure the online readme is current up to the most recent release.

### 5. Merge Your Changes into `master` (and `dev`)

Use:
```
git checkout master
git merge --no-ff release-<version>
```
The commit message must detail what has been done in this release, from a technical angle and mention the Python
version you build with.

Note that for the meta/readme repo it may be less commit noise to just squash your commits and merge with FF.

Merge the `rel-` branch back to dev - the changes on the release branch we always want
to keep (usually they would be just the changes in the Version History html but also
changes that do not affect the users, such as in the build script - and there
is always the chance of some last minute quick fix).

Push.


### 6. Create the Downloads
The packaging scripts filter out all extraneous files from the Mopy directory when creating archives for distribution.  However, it is still a good practice to make a clean clone of the repo in a temp directory. That is  `cd /c/path/to/temp; git clone /c/path/to/wrye-bash`.  Then, you can run the packaging script from that location.

The script must run via the [Python Launcher for Windows](http://stackoverflow.com/questions/341184/can-i-install-python-3-x-and-2-x-on-the-same-computer/13297878#13297878) - easiest way to install this is installing Python 3.3+. Amongst others, this way the script will make sure you build with the right python version.

Run the `scripts/package_for_release.py` script and enter the release version when prompted. This will create an installer, an archive for the Standalone build, and an archive for the Python build in the `scripts/dist` folder.


### 7. Delete the `rel-*` branch:

```
git branch -d rel-<version>
git push origin :rel-<version>
```


### 8. Tag the Release
Now we need to tag the release in the repository. It's easiest to do this at the same time as uploading the packages, so make sure all the previous steps are complete and you have the archives and installer ready to go.
* Go to the repository's [Releases](https://github.com/wrye-bash/wrye-bash/releases) page.
* Click the "Draft a new release button". For the tag version field, use something of the format `v<version>`, like all the other tags. Make sure that the target is the `master` branch. For the release title, use `Wrye Bash v<version>`. 
* In the description box use the markdown changelog from meta (the list of closed issues)
* Drag 'n' drop the 3 packages you generated into the box where it says to. Wait until all 3 packages are listed.
* Click the "Publish release" button. The page will refresh - copy the URL.


### 9. Update the Nexus
We now need to upload the packages to the Nexus pages, and update the information there as well.  On the Nexus site for each game:
* Update the version number.
* Update the Skyrim/Oblivion/etc Nexus Description pages in [meta](https://github.com/wrye-bash/meta "meta") with the new change log and version using `generate_nexus_description` script, then copy the updated descriptions to
Nexus. Be sure to preview the changes here, as the Nexus webpage likes to drop off the ending list item elements `[/*]` between pasting and switching to preview mode.  It may take multiple switching between preview and bbcode mode to correct all the instances of this.
* **NOTE:** The Nexus's new automatic virus scanning likes to flag the Installer as a virus.  When that happens, changes to the page get locked until their staff can review the files.  Make all *other* changes prior to uploading the Installer version.
* Upload each of the generated packages.  Follow this naming convention for the `File name` field.  
 **Installer:** `Wrye Bash <version> - Installer`  
 **Standalone:** `Wrye Bash <version> - Standalone Executable`  
 **Source:** `Wrye Bash <version> - Python Source`  
 Where `<version>` is the version, but replace any periods with an underscore .  So `304.4` would be `304_4`.
* **Situational:** From time to time clean out the `Old version` category of files.  You may want to discuss with other developers how far back is safe to prune.  In practice, any version we're not supporting should not be on a Nexus site.
* Change the previous released files' category from `Main file` to `Old version`


### 10. Update the BethSoft Forums

For each of Bash's threads:
* Update `meta/scripts.values.ini` with the current and previous thread numbers.  This information is used by `generate_first_posts`.
* Update the Skyrim/Oblivion/etc first posts with the new change log and version in the [meta](https://github.com/wrye-bash/meta "meta") repository using `generate_first_posts` script.
* Make a post announcing the release, with a link to the game's applicable Nexus site, as well as the release URL from github.
* Edit (or PM the thread starter) the OP with the updated information.  Use the template you already updated in the [meta](https://github.com/wrye-bash/meta "meta") repository.
* Regenerate the second post running the `generate_second_posts` script from [meta](https://github.com/wrye-bash/meta "meta").  Edit (or PM the authors of those posts) to update with the newly generated second post.