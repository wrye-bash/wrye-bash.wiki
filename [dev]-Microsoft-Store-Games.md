Detecting games that are installed via the Microsoft Store is much more complicated than usual games, due to the way Windows stores them on your hard-drive.
> Note there are varying names given to this platform, all or some might be used by different authors: Windows Store, Microsoft Store, and Game Pass.

## Background
Windows Store stores its games in a virtual file system, and provides a few links into that virtual file system with varying properties.
 - The virtual file systems are stored in `%PROGRAMFILES%\MSIVC\`.
 - A highly protected view of it is accessible via volumes, the initial volume is located at `%PROGRAMFILES\WindowsApps\`.  However installing to different locations can lead to multiple volumes on differing hard drives.
 - Some apps have a "modifiable" component, used for apps that allow users to make changes (aka mods) to the app.  This is the case for Bethesda's games.
 - The location for the first volume's modifiable view is at `%PROGRAMFILES%\ModifiableWindowsApps`.  However, this location cannot be relied upon, in fact even its relative location to the highly protected view is not guaranteed.
 - These view locations are stored in the Windows Registry, but not in a nicely accessible way.
 - Even after finding the correct modifiable location, writing is protected by UAC.  The usual methods for dealing with this should all work (changing permissions, running as admin).
 - From the Mutable view location, executables are in a half-way state of not existing and existing at the same time.  For example testing if `SkyrimSE.exe` exists from Python gives this error: `[WinError 650] The device object parameter is either not a valid device object or is not attached to the volume specified by the file name: 'C:\\Program Files\\ModifiableWindowsApps\\Skyrim Special Edition (PC)\\SkyrimSE.exe`.   The game can still be launched (with a different command), but this means we cannot read the EXE for its file version.

For a read on figuring all this out, see [#585](//github.com/wrye-bash/wrye-bash/issues/585).

Some issues we ran into that lead to this method:
- PowerShell commands can give an `InstallLocation` for the app, but it's the highly protected location.
- There are other registry keys that also give the `InstallLocation`, matching what PowerShell gives.
- Both of these values however, do **not** point to the correct directory.  They both point to the main system drive, even when the actual files are installed to a different drive.
- Even after getting the correct `InstallLocation` for the app, there's no good method to find the modifiable location from that.  For example for one install on my main drive, the `ModifiableWindowsApps` directory is in the same directory as the `WindowsApps` directory.  However for a different install to a different drive, they are not.

## Finding a game
There are multiple steps involved to reliable find the modifiable location for the particular Windows Store App.

### First, you need to know the common name of the game, and Publisher ID for the game.  Currently we only support Bethesda games, so here are those:

#### Publisher IDs
- Bethesda: `3275kfvn8vcwc`

#### Common Names
- Skyrim SE: `BethesdaSoftworks.SkyrimSE-PC`
- Morrowind GOTY: `BethesdaSoftworks.TESMorrowind-PC`
- Oblivion GOTY: `BethesdaSoftworks.TESOblivion-PC`
- Fallout 4: `BethesdaSoftworks.Fallout4-PC`

### Finding the PackageFullName
Next, you can get the full name of the package using common name and Publisher ID.  These are stored as sub-keys of
`HKEY_CLASSES_ROOT\Local Settings\Software\Microsoft\Windows\CurrentVersion\AppModel\Repository\Families\{common_name}_{publisher_id}`
Each sub-key corresponds to a different version and/or architecture, so these should be enumerated.

![Package Full Name](images/ws_package_full_name.png)

### Finding the Package Index
Now that you know the package's full name, we can query the registry for the index the package uses to find its mutable location.  These are stored as a single subkey to
`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModel\StateRepository\Cache\Package\Index\PackageFullName\{package_full_name}`

![Package Index](images/ws_package_index.png)

### Finally finding the Mutable location
Home stretch, the mutable locations are stored in the registry as well, in the string value `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModel\StateRepository\Cache\Package\Data\{index}\MutableLocation`

![Mutable Location](images/ws_mutable_location.png)

## Example: Morrowind GOTY
Here's the steps involved to determine the modding location for Morrowind GOTY on my computer:
1. First, I need the common name and Publisher ID for the game.  These are `BethesdaSoftworks.TESMorrowind-PC` and `3275kfvn8vcwc`  We use those to access `HKEY_CLASSES_ROOT\Local Settings\Software\Microsoft\Windows\CurrentVersion\AppModel\Repository\Families\BethesdaSoftworks.TESMorrowind-PC_3275kfvn8vcwc`.  On my computer, this has a single sub key (you should always enumerate through all of them in the case of multiple versions), that sub key is `BethesdaSoftworks.TESMorrowind-PC_1.0.0.0_x86__3275kfvn8vcwc`, the Package Full Name for my Morrowind install.
2. Next, I need the index for the game.  For this I enumerate `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModel\StateRepository\Cache\Package\Index\PackageFullName\BethesdaSoftworks.TESMorrowind-PC_1.0.0.0_x86__3275kfvn8vcwc` to get its unique sub key `c9` on my computer.
 > It's `c9` on my computer, but it almost always will be something different on your computer.
3. Using the index `c9` and the PackageFullName, I can finally look up the mutable location.  That's stored in the string key `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModel\StateRepository\Cache\Package\Data\c9\MutableLocation`.  On my computer this is `C:\Program Files\ModifiableWindowsApps\Morrowind GOTY (PC)`.

Now I've found the install location for my Morrowind GOTY Microsoft Store version.

From this point there may be complications based on the game.  For example, Morrowind has sub directories based on which language of the game to run.  There's `Morrowind GOTY English`, `Morrowind GOTY French`, and `Morrowind GOTY German`.  For this we can look inside `launcher_settings.cfg` or `MicrosoftGame.Config` and see that those three languages are indeed listed inside.  This indicates that this app uses the Windows language preferences to determine which version to launch.  However it doesn't help with which directory to use for each language.  At this point, I don't see a reliable way to check which one to use.  We can get the system default language, and use a hard-coded map to map that to the subfolders, this is the best I've come up with at this point.
> Other games don't have this issue (except Oblivion).  For example Skyrim SE has the mutable location pointing directly at the desired directory.  This is because Skyrim SE directly handles the language settings within the program, whereas Morrowind has different binaries and everything per language.

## Launching a Game
Once you've found the mutable location for the game, you might thing you're done.  I challenge you: launch the game from the filesystem (not the Xbox App).  This doesn't work because the executable isn't actually there, and unlike other files in the mutable view of the virtual file system, the executable is still protected from modification.  To most programs, it probably shows up as not existing.

So how do you launch the game?  With the windows `start` command.  Execute the following: `start shell:AppsFolder\\{game_id}!{entry_point}`.  Where `{game_id}` is that same `{common_name}_{publisher_id}` used for locating the game.  For Bethesda's games, the `entry_point` is `Game`.  However this might not always be the case.  For other apps, parse `appxmanifest.xml` and find the node `Package->Applications->Application` and read its `Id` attribute.  For example, for SSE the applicable line looks like this:
```xml
<Application Id="Game" Executable="SkyrimSELauncher.exe" EntryPoint="Windows.FullTrustApplication">
```

This makes the full command for SkryimSE:
```start shell:AppsFolder\BethesdaSoftworks.SkyrimSE-PC_3275kfvn8vcwc!Game```


## Common Location References
> Gathered and compiled by the Nexus Mods team.

> Note (lojack): These are the *default* locations for these, but if the user chooses to install them to a different drive the method above should be used to find (in particular) the Mod Install Location.

### Skyrim Special Edition
* **Game Pass Publisher ID:** `3275kfvn8vcwc`
* **Game Pass ID:** `BethesdaSoftworks.SkyrimSE-PC`
* **Mod Install Location:** `C:\Program Files\ModifiableWindowsApps\Skyrim Special Edition (PC)`
* **INI/Saves Location:** `C:\Users\{USER}\Documents\My Games\Skyrim Special Edition MS`
* **Plugins.txt Location 1:** `%LOCALAPPDATA%\Packages\BethesdaSoftworks.SkyrimSE-PC_3275kfvn8vcwc\LocalCache\Local\Skyrim Special Edition MS\Plugins.txt`
* **Plugins.txt Location 2:** `%LOCALAPPDATA%\Skyrim Special Edition MS\Plugins.txt`

### Fallout 4
* **Game Pass Publisher ID:** `3275kfvn8vcwc`
* **Game Pass ID:** `BethesdaSoftworks.Fallout4-PC`
* **Mod Install Location:** `C:\Program Files\ModifiableWindowsApps\Fallout 4 (PC)`
* **INI/Saves Location:**  `C:\Users\{USER}\Documents\My Games\Fallout4 MS`
* **Plugins.txt Location 1:** `%LOCALAPPDATA%\Packages\BethesdaSoftworks.Fallout4-PC_3275kfvn8vcwc\LocalCache\Local\Fallout4 MS\Plugins.txt`
* **Plugins.txt Location 2:** `%LOCALAPPDATA%\Fallout4 MS\Plugins.txt`
> _*Note: The Fallout 4 version on Game Pass does not include any of the DLCs, they can be purchased separately. *_

### Oblivion
* **Game Pass Publisher ID:** `3275kfvn8vcwc`
* **Game Pass ID:** `BethesdaSoftworks.TESOblivion-PC`
* **Mod Install Location:** `C:\Program Files\ModifiableWindowsApps\Oblivion GOTY (PC)`
* **INI/Saves Location:**  `C:\Users\{USER}\Documents\My Games\Oblivion`
* **Plugins.txt Location 1:** `%LOCALAPPDATA%\Packages\BethesdaSoftworks.TESOblivion-PC_3275kfvn8vcwc\LocalCache\Local\Oblivion\Plugins.txt`
* **Plugins.txt Location 2:** `%LOCALAPPDATA%\Oblivion\Plugins.txt`
> _*Note: Oblivion installs several different language versions of the game in separate folders. The mod installation location will vary depending on which version you are trying to play. *_

### Morrowind
* **Game Pass Publisher ID:** `3275kfvn8vcwc`
* **Game Pass ID:** `BethesdaSoftworks.TESMorrowind-PC`
* **Mod Install Location:** `C:\Program Files\ModifiableWindowsApps\Morrowind GOTY (PC)`
* **INI/Saves Location:**  `C:\Program Files\ModifiableWindowsApps\Morrowind GOTY (PC)`
> _*Note: Morrowind installs several different language versions of the game in separate folders. The INI and mod installation locations will vary depending on which version you are trying to play. *_