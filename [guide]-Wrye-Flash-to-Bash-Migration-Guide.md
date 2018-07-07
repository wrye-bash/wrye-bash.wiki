DISCLAIMER: Minimal support will be offered to the **Nexus** pages and those will remain in eternal beta till we have dedicated **Fallout3/NV** developers for Python and C++. (**Utumno**, who has devoted 5 years to refactoring the User Interface to accommodate adding other games to **Wrye Bash**, won't be involved in this effort.  He wants his life back.)  In particular, we need porting of the PBash/CBash patchers from **Valda**'s old version to the current **Wrye Bash** code. So you will need the older **Wrye Flash** to create the "Bashed Patch" file. but can use the newer **Wrye Bash** for all the rest of its features such as BAIN and INI Tweaks and faster loading when switching between the "Installers" and "Mods" tabs.  Currently, it will not support the same patchers as **Valda**'s versions because most patchers are still **Oblivion** specific.

## Introduction

This "migration guide" assumes you already have a valid, functioning installation of "**Wrye Flash** v17.9" or later (WF17) in the installed game root folder (e.g. "\<Steam install path>\Fallout New Vegas\Mopy").  (Originally based upon WB295, the later versions of WF17 contain more internal game file format compatibility than earlier ones.)  It also assumes you are intending to migrate to "**Wrye Bash** v307" or later (WB307) installed OUTSIDE of any game root folder (e.g. "C:\Games\Wrye Bash").  Also that your "Bash Installers" and "Bash Mod Data" folders are located outside of that folder tree (e.g. under "C:\Games\FalloutNV Mods" or similar).  If they aren't, create and copy them to such a folder setup.  Use of the short version of game names is recommended (e.g. "FalloutNV" versus "Fallout New Vegas") for all other than the "game root folder" (where the game is installed).  Then update your WF17 "bash.ini" file to correctly reflect those "moved" folders and test it is finding them correctly.

* GOG Version:  By default, GOG installs the game to "C:\GOG Games\Fallout New Vegas".  Otherwise, as far as WB307 is concerned, there are no differences.

## Preparation

* Backup any folders you are using to test with.  The script file "[WFProfile.cmd](https://github.com/wrye-bash/wrye-bash/wiki/Script---WFProfile.cmd)" will enable you to switch between several **Wrye Flash** save game 'profiles' by renaming "Users\\\<YourAccountName>\AppData\Local\FalloutNV", "Users\Saves", "Bash Installers\Bash", "Bash Mod Data", and the game "Data" folders as appropriate.  See the "**Wrye Bash** General Readme" file "Troubleshooting - Backing Up & Restoring Settings" section for the locations used by WB307 you need to manually backup those files.

  However, the "Restore" function is currently broken in WB307, so be sure you backup the WF17 version of these WB related files manually; especially "Installers.dat".  On closing "Bash Installers" that file gets overwritten and if you didn't get the path to the "Bash Installers" folder correct, WB307 will write out only the markers or an empty file.

* Abstract concept location references: (substitute appropriate actual names where needed)
  * **[Users]** = "C:\Users\\\<YourAccountName>"
  * **[Game]** = the name of the game under discussion, but not specifically the folder where it is installed.
  * **[GameDir]** = the folder where the game itself is actually installed.  Note that the spelling of the folders referred to as **[GameDir]** and **[Game]** may be different (e.g. "Fallout New Vegas" and "FalloutNV" respectively).
  * **[Bash]** = the folder where the new version (e.g. "WB307") has been installed outside of **[GameDir]**.
  * **[Legacy]** = the folder where an older version of WB (e.g. "WF17") has been installed. Typically this will be located inside the **[GameDir]** folder.

* WF17/WB307 related file locations:<br>
  {Curly braces} surround "choose one" of available choices separated by "|".  Double vertical bars "||" are table field separators.  (Any specific filenames mentioned are for the purpose of identifying its function and ensuring the correct folder has been identified.  Other files present should also be backed up.)

  * **{[Bash] | [GameDir]}\Mopy** || Contains main Bash files such as "bash.ini" & "bash_default.ini". If you're working on any localization files in "{Mopy | bash\Mopy}\l10n" you may want to back them up as well.
  * **[Bash]\Mopy\Bash Patches\[Game]** || Contains "taglist.yaml": WB307 tags for specific mods
  * **[GameDir]\Data\Bash Patches** || Contains CSV files used by the import/export functions. Back up any CSV files you've exported and want to keep.
  * **[GameDir]\Data\Docs** || Contains installed mod "readmes". Doesn't need backing up.
  * **[GameDir]\Data\INI Tweaks** || Contains "[Game] INI tweak files". Only needs backing up if you've added custom INI tweaks directly.
  * **[Game] Mods** (may be in the same folder as **[GameDir]**, but should not be under "Data") || Contains "Bash Installers" and "Bash Mod Data" sub-folders. It is important to back this up.  Note there may be some differences in these folder names between versions of "WF17" and "WB307" folders.  For instance: "Fallout 3 Mods" and "Fallout New Vegas Mods" for WF17, and "Fallout3 Mods" and "FalloutNV Mods" for WB307.  You can rename the WB17 folders to match the WB307 ones for consistency but be sure to update the appropriate "bash.ini" file to reflect the change.
  * **[Game] Mods\Bash Installers** || Contains BAIN packages and "Bash" sub-folder. It is important to back this up.
  * **[Game] Mods\Bash Installers\Bash** || Contains "Installers.dat", "Converters.dat".  (BAIN Markers are stored there as well as package install order, installed status, etc.).
  * **[Game] Mods\Bash Mod Data** || Contains "Table.dat".(Installed plugins which are loaded into "Mods" tab.)
  * **[Users]\Documents\My Games\[Game]** || Contains "*.ini", "BashSettings.dat", "BashLoadOrders.dat". (Various related WB paths and interface window size/positions. It is important to back this up.)
  * **[Users]\AppData\Local\[Game]** || Contains "Plugins.*", "NVDLCList.*". (lists "active" plugins, from the "Mods" tab. Load order information is based on current file 'modification' times.)

* Open your current "Legacy" version of Wrye Bash (e.g. "Wrye Flash v17.9" or later).
* Select the 'Installer' (BAIN) tab and then "\<Right-click>" on the 'Package' field header.  Then select ' "List Packages" | "Only Show Installed?" ' and choose "No" to select your entire list of packages whether installed or not.  Note this includes any "Markers" you may have added.  Copy from the popup window into your Windows Clipboard and then save to a text file (e.g. "WF17-7 BAIN Packages_\<date>-Game.txt") for reference.
* Select the 'Mods' tab' and disable/uncheck the "Bashed Patch" (BP) file.  Re-enable any deactivated plugins so everything except the BP is "active".  Then "\<Right-click>" on the "File" field header and select "List Mods".  Note the popup window only lists "Active Mod Files", which is why it was necessary to disable the BP.  Copy from the popup window into your Windows Clipboard and then save to a text file (e.g. "WF17-7 Mod Plugins_\<date>-Game.txt") for reference later.
* At least until the Fallout patchers are integrated into WB307+, you have to perform a "side-by-side" install of both WF17 and WB307.  It can be done but the complexity depends upon which type of build ("Standalone" or "Python") of WF17 you installed, and whether it was into the game folder.  You may want to install the opposite type of build for WB to ensure complete separation of the two: i.e. if the WF17 installed was the "Standalone" version, then you want to install the Python version of WB307; or vice versa.  Regardless, installation to a separate folder from the game folder or any previous WB/WF install is recommended.  If you desire to test the WB development test builds as they are released, then you will want the Python version.  The "Standalone" version is compiled much less frequently; generally only when a formal "beta" version is released.  (You probably could install two versions of the same type ("Standalone" or "Python") to different folders outside of the game folder, but that was not tested in writing this document.)  The potential problems can arise where both WF17 and WB307 use (write to) the same locations.
  * If installing the Python version, then install all the **Wrye Bash** related Python packages first.  The included script "install_python.cmd" will do this in the correct sequence.  Just adjust the "set srcpath=" variable line to point to where you have downloaded the relevant files.  The "destpath=" line is not actually used, but you might want to set it for reference as to where you installed the Python files.  Everything except the "VCForPython27" files will go into that one folder.
* Create a "Wrye Bash" folder outside of the game folder path.  Something relatively high level in the path such as "C:\Games\Wrye Bash".  Unpack the current version of **FO3/FNV** supported **Wrye Bash** v307 (or later) archive into that folder.  You don't want any subfolders with version names like "wrye-bash-150-fo3-fnv-support" under that folder as they will just make for a longer command line.  All you should have are "Wrye Bash\Mopy" and "Wrye Bash\scripts" and the default loose files:
  * ".gitattributes"
  * ".gitignore"
  * "Contributing.md"
  * "issue_template.md"
  * "Readme.md"
* Create a shortcut to the "Wrye Bash\Mopy\Wrye Bash Launcher.pyw" file.  It's "Start In" field should be the same folder path.
* Copy the "bash_default.ini" file as "bash.ini" in the same folder.  (If you haven't made any manual adjustments to this file, the default install of WB will probably find everything just fine.  But if it doesn't, you might lose some information.  Best to play it safe.  Note: You do not have to copy the entire "bash_default.ini".  You can just create a "bash.ini" with only the relevant sections and key value pairs.)  Then edit the following to point to your existing WF17 folders so WB307 will find your existing BAIN and "Mods" tab data.  Use the existing "Oblivion" variable names for all game versions.  These variable names are the only ones WB307 will recognize.
* By default if you don't set these, WB307 will set and create the folders under the same "\<install path>" to the [GameDir] (e.g. "C:\Games\\Steam\steamapps\common\[Game] Mods".
  * **sOblivionMods=C:\Games\\[Game] Mods**  (up to but excluding "Bash Installers" folder (which WB adds); contains mod "packages").
  * **sBashModData=C:\Games\\[Game] Mods\Bash Mod Data** (contains "Table.dat": Installed packages loaded into BAIN tab.)
  * **sInstallersData=C:\Games\\[Game] Mods\Bash Installers\Bash** (contains "Installers.dat": contains markers for BAIN tab.)
  * **sOblivionPath=C:\Games\\SteamLibrary\steamapps\common\[GameDir]**
  * **sUserPath=C:\Users\\\<YourAccountName>**
  * **sPersonalPath=C:\Users\\\<YourAccountName>\Documents**
  * **sLocalAppDataPath=C:\Users\\\<YourAccountName>\AppData\Local** (subfolder "[Game]" contains "plugins.txt": which plugins to load into "Mods" tab.)
  * **bSteamInstall=True**
  * **iKeepLog=1**
  * **sLogFile=Mopy\bash.log**
  Failure to set up the "bash.ini" file correctly is likely to result in WB307 failing to recognize needed files, and create new ones without your existing data: overwriting the existing ones.  If you failed to back them up, you will have no choice but to rebuild the information by hand, referring to the "reference" files created earlier (e.g.:)
  * "WF17-7 BAIN Packages_\<date>-Game.txt"
  * "WF17-7 Mod Plugins_\<date>-Game.txt"

Upon starting, but before the "Wrye Bash" splash screen appears, pythonw.exe for WB307 will report "a different version of **Wrye Bash** was previously installed."  (Version "43" = WF17) and ask if you want to save them in a backup file before they are overwritten.  You need to have chosen and prepared a destination folder to use beforehand under the "[Game] Mods\Bash Mod Data" folder.  Ensure this folder allows your account "full control" permissions.

* Review the previous "preparation work" to ensure you haven't overlooked anything.  From here on, you will need to use your prepared backups to restore if anything goes wrong.

## What's going to happen

**Wrye Bash** will open to the "Mods" tab, and look in the "bash.ini" file for the "sLocalAppDataPath=" to read the "plugins.txt" list of plugins to load, or populate it with a list of all the plugins it finds in the "[GameDir]\Data" folder.  Those from the "[GameDir]\Data" folder will initially be "inactive" (as in "unselected") and sorted alphabetically.  That is unless it finds the "plugins.txt" file; in which case the plugins are then automatically "selected" as "active" and in sort order.  This is usually quite quick.

Switching to the "Installers" (aka "BAIN") tab, WB307 looks for the "Table.dat" file in the "bash.ini" file "sBashModData=" line for a list of installed packages.  It performs an internal version check to determine which version of WB/WF the table is from.  If it is able to correctly detect your "tables.dat" file, or it is not the version supported by WB307, it will offer to create a backup archive file.  Let it, but that "restore a backup" process is currently broken and unable to read from the file.  Don't count on it.  (If the backup file is not found, check that the destination folder is not set to "Read Only".)

In addition it looks in the "bash.ini" file "sInstallersData=" line for the "Installers.dat" file that contains your previously defined "markers" for BAIN.  If that file is not found, it adds the marker "==Last==" to the bottom of the package list.  Then it scans both the "[Game]\Data" folder and the "bash.ini" file "sOblivionMods=" folder looking for the sub-folder "Bash Installers" which should contain your "mod packages" (archive files). These scans are for building CRCs of those files for comparison purposes to detect changes in them, and are what takes so long initially.  This will take some minutes depending upon the number of files to be processed.  There is a progress window so you will know if it gets hung up.

Upon exiting WB307, it will write out it's current list of the "Installers" and "Mods" tabs to their respective files.  It's at this point you will lose any information from your WF17 install that was not properly populated into WB307.  It is best to "Abort" (\<Ctrl-C>) out of WB307 or kill the program in the Windows "Task Manager" instead of a clean exit in that circumstance.

## Starting WB307 for the first time

Launching "\<install path>\Mopy\Wrye Bash Launcher.pyw" by itself may attempt to install a 64-bit version of "Active-Python".  You don't want or need this; it's indicating your Python directory was not found in the system environmental "PATH" setting.  (A "reboot" may be required for the change in that "PATH" variable to be picked up.)  Edit the shortcut to run the WB Launcher to include your Python install path (e.g. "C:\Python27") and use "pythonw.exe".  For example, set the shortcut command line similar to this:

   `C:\Python27\pythonw.exe "\<WB install path>\Mopy\Wrye Bash Launcher.pyw"`

The "double quotation marks" are required around the part of the path with embedded spaces.

Upon starting, but before the "Wrye Bash" splash screen appears, pythonw.exe for WB307 will report "a different version of **Wrye Bash** was previously installed."  (Version "43" = WF17) and ask if you want to save them in a backup file before they are overwritten.  If you do not, any previous backup settings file will be deleted.

The "Wrye Bash" splash screen should appear.  Otherwise you will see a "debug" popup window reporting an error occurred.  In that event, copy the contents to the Windows clipboard and send it in a report to the location given.  Be sure to include your Windows version (and "service pack") along with the version and type ("standalone" or "python") of **Wrye Bash** you have installed.

After a few moments the main WB interface screen with the "Mods" tab selected will appear.  Some of the "\<right-pane>" columns and fields of the "Mods" tab may need adjusting before you can read everything they have to convey.

It should have the same plugins selected as in your reference "Mod Plugins" file (e.g. "WF17-7 Mod Plugins_\<date>-Game.txt"), though you may have some ESMs in slightly different sequence causing "orange" boxes indicating "master file"  order issues.  (The "Masters" field in the "\<right-pane>" will show the expected order as you select each "orange" box.)  

If it doesn't have your plugins, then it did not find the game folder and you will need to create and add that to the "bash.ini" file located in your "[Bash]\Mopy" folder as described in the "Advanced Readme" file under "Alternate Install Locations".  (See the notes about the "bash.ini" entries below.)  Note the version of **Wrye Flash/Bash** will appear in the "title bar" (e.g. "Wrye Flash NV 307: , \<[Game] | Default>").  Check this to ensure you are seeing the version you expect.

Select the "Installers" tab.  You will be asked if you want to "enable Installers".  If you choose to do so, it will take some minutes to build the list of mod plugins found in your current "Bash Installers" and their CRCs. (While it says "5 minutes", it actually depends upon the number of files present; be patient as long as the displayed progress bar is still advancing.  600+ files took approximately 14:30 minutes on an older Win7 3.2GHz system with 8GB of RAM.)  Once this has been done, the process of switching between the "Installers" and "Mods" tabs will go much faster in the future (approximately 30 seconds), so it is recommended to do so now.  If you choose "No", you can still do so later at any time by "\<Right-click>" on the "Installer" tab's "Package" column header and selecting 'Enabled' from the middle of the "context menu" that then appears.  It is suggested you initially say "No" just to see if your "markers" are detected.

* If you find you do not have your WF17 "marker" entries, it means you need to add the correct "sInstallersData" entry as it failed to find the "Installers.dat" file.

If the markers are present, then you can enable the "Installers" from the "Installers" Tab context menu.

* If your BAIN packages are not sorted correctly among your "markers", it means you need to add the correct "sBashModData=" line in the "bash.ini" file.  It failed to find the "Table.dat" with the Installed packages which are loaded into BAIN.

* If you do not have your "packages", then you need to "\<Right-click>" on the "Installers" tab's "Package" column header and selecting 'Open' from the "context menu" that then appears.  This will open a **Windows Explorer** window to the folder where WB307 is looking for the "Bash Installers" folder.  Take careful note of exactly what path is displayed.

See the "**Wrye Bash** General Readme" file "Backing Up & Restoring Settings" section for the locations used by WB307 related files.

## Switching from WB307 back to WF17 (and vice versa)

The "Load Order" should all be present, but likely is not sorted in "load order sequence".  This is easily corrected by just "\<Left-click>" on the "Load Order" column label at the top of the window, just under the tabs.  (Each time you click on this column header it will reverse the sort order.  This applies to all headers that can be sorted.)

The same thing can occur upon switching to the "Installers" (BAIN) tab.  Here just "\<Left-click>" on the "Order" column label.

Each time you switch from WF17 back to WB307 it is going to prompt you if you want to save your settings.  If you do, it should save them with different date/time stamps as part of the backup filename.  However, once you close WB307, it will delete that saved backup settings file, so you will need to copy it else where if you desire to keep them.  (It's not supposed to do that, but it does until the problem is traced down and fixed.)

## Resetting for tests
Rename or otherwise remove the following current files (and ".bak" versions) and restore your WF17 backups:

* **[Users]\Documents\My Games\\[Game]** || BashSettings.dat, BashLoadOrders.dat.
* **[Game] Mods\Bash Installers\Bash** || Installers.dat.
* **[Game] Mods\Bash Mod Data** || Table.dat

## Summary
You will still need to use WB17 to build your Bash Patch file until WB307 is able to get coders to rebuild the patchers.  But you can take advantage of the improvements in WB307 to deal with all other aspects of your **FO3/FNV** game load order in the meantime.  Fortunately this is relatively painless once you have things installed.