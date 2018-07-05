```
@echo off
::REM This script is public domain.  It works as designed for the original author.  
::REM Everything that needs to be editted are grouped together under the ':INIT' label.
::REM Use at your own risk.  Make backups.  No support or warranty is offered.
::REM Run from the Windows "command prompt" line or a shortcut with the command line:
::REM   "%comspec% /k <path>\WFProfile.cmd".
::REM Note: Only first 6 chars of ':Label' names are significant.
::REM 'tee' is an (optional) GnuWin32 version of the Unix utility.
::REM It directs output to both the console (screen) and the designated file simultaneously.
::REM It is a separate install and available for free from [http://gnuwin32.sourceforge.net/].
```
```
::REM Wrye Flash Profiles - Here 'profile' refers to a saved game install/load order by WF.
::REM Script checks for missing profile folder; that must be the current one.
::REM Rename current version default folders to profile version; then
::REM Rename desired profile version to default folder names.
::REM [Bash] refers to an install located outside of the [GameDir] folder.
::REM Bash related files: envars conform to those used in BASH.INI file where possible.
::REM {[Bash]|[GameDir]}\Mopy: If you're working on any localization files in
::REM   "{Mopy|bash\Mopy}\l10n" you may want to back them up as well.
::REM   Contains main Bash files such as "bash.ini" & "bash_default.ini".
::REM [Bash]\Mopy\Bash Patches\[Game]: "taglist.yaml" (tags for specific mods)
::REM   no Wrye BASH.INI variable (folder created during install).
::REM [GameDir]\Data\Bash Patches: Contains CSV files used by the import/export functions.
::REM   Back up any CSV files you've exported and want to keep.
::REM [GameDir]\Data\Docs: Contains installed mod ReadMes. Doesn't need backing up.
::REM [GameDir]\Data\INI Tweaks: Contains INI tweak files. Only needs backing up if you've
::REM   added custom INI tweaks directly instead of from BAIN packages.
::REM [Game] Mods (may be in the same folder as [GameDir], but should not be under "Data"):
::REM   sOblivionMods= Contains "Bash Installers" and "Bash Mod Data" sub-folders.
::REM [Game] Mods\Bash Mod Data: (Installed plugins which are loaded into "Mods" tab.)
::REM   sBashModData= Contains "Table.dat".
::REM [Game] Mods\Bash Installers: Contains BAIN packages and "Bash" sub-folder.
::REM   no Wrye BASH.INI variable (folder created during install).  Contains "Bash" subfolder.
::REM [Game] Mods\Bash Installers\Bash: (BAIN Markers are stored there as well as package
::REM   install order, installed status, etc.).
::REM   sInstallersData= Contains "Installers.dat", "Converters.dat".
::REM [GameDir] Game directory containing executables.
::REM   sOblivionPath= (used if the game folder doesn't have the "Mopy" subfolder.)
::REM [Users]: User Profile folder.
::REM   sUserPath= Contains "Documents" and "AppData\Local" subfolders.
::REM [Users]\Documents: (various related Bash paths and interface window size/positions.)
::REM   sPersonalPath= Contains "My Games\[Game]" folder with "*.ini", "BashSettings.dat",
::REM     "BashLoadOrders.dat".
::REM [Users]\AppData\Local\[Game]: (lists "active" plugins, from the "Mods" tab.
::REM   Load order information is based on current file 'modification' times.)
::REM   sLocalAppDataPath= Contains "Plugins.*", "NVDLCList.*".
```
```
setlocal
cls
:: Check for necessary Windows version so script works correctly.
set ERRMSG=This version of Windows is not supported
if not %OS%~==Windows_NT~  goto :ABORT
```
```
:INIT
set ERRMSG=INIT Unexpected error
::REM DBug: 0-2; > zero displays more detailed messages, but doesn't actually execute commands.
::REM DBug > 1 causes normally fatal condition results to be ignored so testing continues.
set DBug=0
```
```
::REM Change these variables as required for your situation.
set sOblivionMods=E:\Games\FalloutNV Mods
set sBashModData=%sOblivionMods%\Bash Mod Data
set sInstallersData=%sOblivionMods%\Bash Installers\Bash
set sOblivionPath=E:\Games\SteamLibrary\steamapps\common\Fallout New Vegas
set sUserPath=C:\Users\Lane
set sPersonalPath=%sUserPath%\Documents
set sLocalAppDataPath=%sUserPath%\AppData\Local\FalloutNV
set sUserGamePath=%sPersonalPath%\My Games\FalloutNV
set sTAGLPath=E:\Games\Wrye Bash\Mopy\Bash Patches\FalloutNV
```
```
::REM These 'profile' names must be space separated and not have any spaces embedded in their names.
set ProfileList=Game MultiMerge Test
```
```
::REM Shouldn't need to change anything below this point.
set RET=0
set CurProf=
set ChkCntr=0
set SetCntr=0
```
```
::REM 'tee' directs output to both the console (screen) and the designated file simultaneously.
::REM This tests for it in the command path and only uses it if found.  Otherwise output only gets displayed.
set TeeOUT=
set logfile=%0.log
set logfile=%logfile:"=%
@echo SCRIPT: Starting logfile [%logfile%] at [%Date% %Time%] | tee %logfile%
for /F %%z in ('FINDSTR /B /C:SCRIPT: %logfile%') do if not %%z~==~  goto :GotTEE
if %TeeOUT%~==~  goto :MAIN
```
```
:GotTEE
set TeeOUT=^| tee -a %logfile%
if %DBug% GTR 0  @echo SCRIPT: Setting to "appending TeeOUT with pipe"
```
```
:MAIN
set ERRMSG=MAIN Unexpected error
```
```
:CURDATA
::REM Check for missing 'Data' profile; that must be the current one.
pushd %sOblivionPath%
set ERRMSG=CURDATA Failed to identify existing DATA folder for PUSHD
if not exist "%sOblivionPath%\Data\."  goto :ABORT
```
```
::REM As long as each CALL returns "RET=1", assume everything is in sync.
for %%z in (%ProfileList%) do if not exist "%sOblivionPath%\Data-%%z\."  set CurProf=%%z
if not %CurProf%~==~  call :CURRPROF %CurProf%
set ERRMSG=PROCEED Failed to identify existing profile by absence of any Data folder
if %DBug% GTR 1  @echo SCRIPT: CURDATA-CURRPROF returned [%RET%] %TeeOUT%
if 0 EQU %RET%  goto :ABORT
```
```
@echo SCRIPT: Current Profile identified as [%CurProf%] %TeeOUT%
@echo .  %TeeOUT%
```
```
::REM Parameter 1: Mandatory desired predefined profile name
set NextProf=%1
set ERRMSG=No 'Desired Profile' parameter passed
if %NextProf%~==~  goto :HELP
```
```
:PARMCHK
set ERRMSG=PARMCHK Invalid desired profile name [%NextProf%].  Case sensitive (medial case) names.
for %%z in (%ProfileList%) do if %NextProf%~==%%z~  if NOT %CurProf%~==%NextProf%~  goto :NEWPROF
goto :HELP
```
```
:NEWPROF
::REM "NextProf" will become the new Default location profile.
set PSET="%sOblivionPath%" "Data-%NextProf%" "FalloutNV.esm" 1
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed NEWPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=NEWPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
```
```
@echo SCRIPT: NextProf [%NextProf%] confirmed as valid. %TeeOUT%
if %DBug% GTR 0  pause
@echo . %TeeOUT%
```
```
set ERRMSG=Having both Current [%CurProf%] and Next [%NextProf%] Profiles the same is fatal
if %CurProf%~==%NextProf%~  goto :ABORT
```
```
@echo SCRIPT: Preparing to switch from [%CurProf%] to [%NextProf%] as working Profile. %TeeOUT%
@echo . %TeeOUT%
```
```
:CHKPROF
::REM Umbrella process informing files and folders to check prior to action.
::REM Verify current profile has required files and sub-folder is empty for all files before moving anything.
::REM See subroutine ":CHECKS" for parameter definitions. Enclose strings in double quotes.
@echo SCRIPT: CHKPROF Starting pre-op validation of related files and folders. %TeeOUT%
set RET=0
```
```
::REM Check that default files (Current) Profile destination dir is empty.
set PSET="%sLocalAppDataPath%" "BPlugins-%CurProf%" "plugins.txt" 0
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
```
```
::REM Check for expected files in desired (Next) Profile
set PSET="%sLocalAppDataPath%" "BPlugins-%NextProf%" "plugins.txt" 1
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
```
```
::REM Check that default files (Current) Profile destination dir is empty.
set PSET="%sInstallersData%" "BAIN-%CurProf%" "installers.dat" 0
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
```
```
::REM Check for expected files in desired (Next) Profile
set PSET="%sInstallersData%" "BAIN-%NextProf%" "installers.dat" 1
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
```
```
::REM Check that default files (Current) Profile destination dir is empty.
set PSET="%sBashModData%" "BTable-%CurProf%" "table.dat" 0
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
```
```
::REM Check for expected files in desired (Next) Profile
set PSET="%sBashModData%" "BTable-%NextProf%" "table.dat" 1
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
```
```
::REM Check that default files (Current) Profile destination dir is empty.
set PSET="%sUserGamePath%" "BashINI-%CurProf%" "*.ini" 0
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
```
```
::REM Check for expected files in desired (Next) Profile
set PSET="%sUserGamePath%" "BashINI-%NextProf%" "*.ini" 1
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
```
```
::REM Check that default files (Current) Profile destination dir is empty.
set PSET="%sUserGamePath%" "BashSet-%CurProf%" "bash*.dat" 0
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
```
```
::REM Check for expected files in desired (Next) Profile
set PSET="%sUserGamePath%" "BashSet-%NextProf%" "bash*.dat" 1
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
```
```
::REM Taglist extension changed over time.  YAML version is latest.  Treated as 'not required'.
::REM Check that default files (Current) Profile destination dir is empty.
set PSET="%sTAGLPath%" "Taglist-%CurProf%" "taglist.*" 0
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
```
```
::REM Check for expected files in desired (Next) Profile
set PSET="%sTAGLPath%" "Taglist-%NextProf%" "taglist.*" 0
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
```
```
::REM Renaming Data folders instead of moving them.
::REM Check that default files (Current) Profile destination dir is empty.
set PSET="%sOblivionPath%" "Data" "FalloutNV.esm" 1
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
```
```
::REM Check for expected files in desired (Next) Profile
set PSET="%sOblivionPath%" "Data-%NextProf%" "FalloutNV.esm" 1
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
```
```
::REM Renaming Save folders instead of moving them.
::REM Check that default files (Current) Profile destination dir is empty.
set PSET="%sUserGamePath%" "Saves" "*.fos" 1
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
```
```
::REM Check for expected files in desired (Next) Profile
set PSET="%sUserGamePath%" "Saves-%NextProf%" "*.fos" 1
if %DBug% GTR 0  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
```
```
@echo SCRIPT: Completed validation of [%ChkCntr%] related files and folders; ready to commit actions. %TeeOUT%
@echo SCRIPT: Last chance to {Ctrl+C} cancel if anything does not look right ... %TeeOUT%
pause
```
```
@echo SCRIPT: Proceeding to MOVPROF ... %TeeOUT%
@echo . %TeeOUT%
```
```
:MOVPROF
::REM Umbrella process informing files and folders on which to take action.
::REM Move current files to CurProf folder, then NextProf files as current ones.
::REM See subroutine ":MOVES" for parameter definitions. Enclose strings in double quotes.
@echo SCRIPT: MOVPROF Commencing actions on related files and folders. %TeeOUT%
set RET=0
```
```
::REM BPlugins has two sets of file patterns: "Plugins.*", "NVDLCList.*".
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sLocalAppDataPath%" "BPlugins-%CurProf%" "plugins.*" "BPlugins-%NextProf%" 1
if %DBug% GTR 0  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
```
```
::REM BPlugins has two sets of file patterns: "Plugins.*", "NVDLCList.*".
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sLocalAppDataPath%" "BPlugins-%CurProf%" "NVDLCList.*" "BPlugins-%NextProf%" 0
if %DBug% GTR 0  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1
```
```
::REM BAIN "Bash" subfolder has two sets of files matching one pattern: "Installers.dat", "Converters.dat".
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sInstallersData%" "BAIN-%CurProf%" "*.dat" "BAIN-%NextProf%" 1
if %DBug% GTR 0  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1
```
```
::REM BTable has one file: "table.dat".
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sBashModData%" "BTable-%CurProf%" "table.dat" "BTable-%NextProf%" 1
if %DBug% GTR 0  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1
```
```
::REM BashINI has two sets of files matching one pattern: "Fallout*.ini", "Geck*.ini".
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sUserGamePath%" "BashINI-%CurProf%" "*.ini" "BashINI-%NextProf%" 1
if %DBug% GTR 0  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1
```
```
::REM BashSet has two sets of files matching one pattern: "BashSetting.dat", "BashLoadOrders.dat".
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sUserGamePath%" "BashSet-%CurProf%" "bash*.dat" "BashSet-%NextProf%" 1
if %DBug% GTR 0  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1
```
```
::REM Taglist set has one file pattern: "taglist.*"
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sTAGLPath%" "Taglist-%CurProf%" "taglist.*" "Taglist-%NextProf%" %REQTAGL%
if %DBug% GTR 0  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1
```
```
:DIREN
::REM DATA has many subfolder and file patterns, requiring "renaming" folder instead of "moving" files.
::REM 1: base path, 2: Default dir, 3: CurProfile dir, 4: check file, 5: NextProfile dir
set PSET="%sOblivionPath%" "Data" "Data-%CurProf%" "FalloutNV.esm" "Data-%NextProf%"
if %DBug% GTR 0  @echo SCRIPT: RENAMS Passing [%PSET%] %TeeOUT%
call :RENAMS %PSET%
set ERRMSG=Failed MOVPROF-RENAMS for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-RENAMS for [%PSET%] returned [%RET%]
call :RETRESULT Rename
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1
```
```
::REM SAVES has many subfolder and file patterns, requiring "renaming" folder instead of "moving" files.
::REM 1: base path, 2: Default dir, 3: CurProfile dir, 4: check file, 5: NextProfile dir
set PSET="%sUserGamePath%" "Saves" "Saves-%CurProf%" "*.nvse" "Saves-%NextProf%"
if %DBug% GTR 0  @echo SCRIPT: RENAMS Passing [%PSET%] %TeeOUT%
call :RENAMS %PSET%
set ERRMSG=Failed MOVPROF-RENAMS for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-RENAMS for [%PSET%] returned [%RET%]
call :RETRESULT Rename
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1
```
```
@echo SCRIPT: Completed MOVPROF action on [%SetCntr%] related files and folders. %TeeOUT%
set ERRMSG=Number of sets moved [%SetCntr%] NOT equal to number checked [%ChkCntr%]
if %SetCntr% NEQ %ChkCntr%  goto :ABORT
```
```
@echo SCRIPT: Number of sets moved [%SetCntr%] equal number checked [%ChkCntr%].  Success! %TeeOUT%
@echo SCRIPT: MAIN procedure done. %TeeOUT%
goto :DONE
```
```
::REM === Subroutines follow ===
```
```
:RETRESULT
::REM Standardized result report.
::REM 1: Action causing result (Check, Move, Rename)
set PActn=%1
if %PActn%~==~   set PActn=Unspecified action
if %DBug% GTR 0  (
   @echo SCRIPT: %RETMSG% %TeeOUT%
   if %DBug% GTR 1  pause
)
::REM When returned from being substituted on an 'endlocal' line, tunnelled var has a space appended.
::REM Consequently, RET var must be placed on the right side of a numerical relational condition test.
::REM ABORT displays ERRMSG.
if 0 EQU %RET%  goto :ABORT
```
```
@echo SCRIPT: Successful %PActn% for [%PSET%]. %TeeOUT%
if %DBug% GTR 0  @echo . %TeeOUT%
goto :EOF
```
```
:CURRPROF
::REM Default location profile is "Data", and assumed to have been renamed from "CurProf".
::REM 1: current profile name
setlocal
set RET=0
set P1=%1
if not %DBug%~==~  @echo SCRIPT: CURRPROF Checking for identity of current profile [%P1%]. %TeeOUT%
set ERRMSG= Failed to get CurProf parameter [%P1%]
if %CurProf%~==~  goto :ABORT
```
```
set ERRMSG=Unexpectedly found Current Profile folder [%sOblivionPath%\Data-%P1%\]
if exist "%sOblivionPath%\Data-%P1%\."  (
   goto :ABORT
) else (
   set RET=1
)
```
```
if %DBug% GTR 1  @echo SCRIPT: CURRPROF returning [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:CHECKS
::REM Subroutine validating passed files and folders thru individual subroutines.
::REM Called from 'CHKPROF'.
::REM 1: base path, 2: Profile dir, 3: check file, 4: Success is: 0 = not required; 1 = required
::REM 'Required' parameter determines if missing file is fatal (0).
setlocal
set RET=0
if %DBug% GTR 1  @echo SCRIPT:  CHECKS received 1:[%1] 2:[%2] 3:[%3]; Required 4:[%4] %TeeOUT%
::REM Parm1 = base path
set Parm1=%1
set Parm1=%Parm1:"=%
::REM Parm2 = Profile dir
set Parm2=%2
set Parm2=%Parm2:\=%
set Parm2=%Parm2:"=%
::REM Parm3 = check file
set Parm3=%3
set Parm3=%Parm3:"=%
::REM Parm4: Success is: 0 = not required; 1 = required
set Parm4=%4
```
```
::REM Check for target file presence in parameter dir.
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
set PSET="%Parm1%" "%Parm2%" "%Parm3%" %Parm4%
if %DBug% GTR 1  @echo SCRIPT:  CHECKS-DIRCHK for target file presence in parameter dir [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
set ERRMSG=CHECKS-DIRCHK Failed for target file [%Parm3%] presence in [%Parm1%\%Parm2%]; Required [%Parm4%]
if %DBug% GTR 1  @echo SCRIPT:  CHECKS-DIRCHK for target file returning [%RET%] %TeeOUT%
::REM DIRCHK return of 2: file not found in parameter dir and not required
if 1 EQU %RET%  goto :EOF
```
```
::REM File not found; does dir exist?
if %DBug% GTR 1  (
   @echo SCRIPT:  %ERRMSG%. %TeeOUT%
   @echo SCRIPT:  CHECKS Proceeding to NULDIR check for existing dir ... %TeeOUT%
)
::REM See subroutine ":NULDIR" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: check file, 4: Success is: 0 = not required; 1 = required
set PSET="%Parm1%" "%Parm2%" "." 1
if %DBug% GTR 1  @echo SCRIPT:  CHECKS-NULDIR for parameter dir [%PSET%] %TeeOUT%
call :NULDIR %PSET%
set ERRMSG=CHECKS-NULCHK Failed to find file [%Parm3%] in parameter dir ["%Parm1%"] ["%Parm2%"] %TeeOUT%
if %DBug% GTR 1  @echo SCRIPT:   NULDIR Returned status [%RET%] %TeeOUT%
if %DBug% GTR 1  @echo SCRIPT:  CHECKS-NULDIR returning [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:NULDIR
::REM Check for empty parameter Profile dir.  Called from 'CHECKS'.
::REM 'Required' parameter determines if missing/occupied dir is fatal (0).
::REM 1: base path, 2: Profile dir, 3: check file, 4: Success is: 0 = not required; 1 = required
::REM 'Required' parameter determines if missing file is fatal (0).
setlocal
set RET=0
if %DBug% GTR 1  @echo SCRIPT:  NULDIR received 1:[%1] 2:[%2] 3:[%3]; Required 4:[%4] %TeeOUT%
::REM P1 = base path
set P1=%1
set P1=%P1:"=%
::REM P2 = Profile dir
set P2=%2
set P2=%P2:\=%
set P2=%P2:"=%
if NOT %P2%~==~  set P2=\%P2%
::REM P3 = check file
set P3=%3
set P3=%P3:"=%
::REM P4: Success is: 0 = not required; 1 = required
set P4=%4
```
```
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
::REM With 'required' = 0, dir failure is non-fatal and permitted.
::REM 'MKPROF' handles Aborting if needed.
set PSET="%P1%" "%P2%" "." 1
if %DBug% GTR 1  @echo SCRIPT:   NULDIR-DIRCHK Check for existing parameter dir [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
set ERRMSG=NULDIR-DIRCHK Failed to find existing parameter dir [%P2%] in [%P1%]; Required %P4%]
if %DBug% GTR 1  @echo SCRIPT:   NULDIR-DIRCHK Returning parameter dir status [%RET%] %TeeOUT%
::REM When 'required', must create dir.
if 0 EQU %RET%  (
   @echo SCRIPT: %ERRMSG%. %TeeOUT%
   set PSET="%P1%" "%P2%" "" 1
   if %DBug% GTR 1  @echo SCRIPT:   NULDIR-MKPROF Choice to create parameter dir [%PSET%] %TeeOUT%
   call :MKPROF %PSET%
   set ERRMSG=NULDIR-MKPROF Failed to create parameter Profile dir [%P2%] in [%P1%]; Required %P4%]
   if %DBug% GTR 1  @echo SCRIPT:   NULDIR-MKPROF Returning parameter Profile dir status [%RET%] %TeeOUT%
   )
)
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:DIRCHK
::REM Check passed Dir for file.  Called from 'CHECKS' and others.
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
setlocal
set RET=0
if %DBug% GTR 1  @echo SCRIPT:  DIRCHK received 1:[%1] 2:[%2] 3:[%3]; Required 4:[%4] %TeeOUT%
::REM P1 = base path
set P1=%1
set P1=%P1:"=%
::REM P2 = Profile dir
set P2=%2
set P2=%P2:\=%
set P2=%P2:"=%
if NOT %P2%~==~  set P2=\%P2%
::REM P3 = check file
set P3=%3
set P3=%P3:\=%
set P3=%P3:"=%
::REM P4: Success is: 0 = not required; 1 = required
set P4=%4
```
```
if %DBug% GTR 1  @echo SCRIPT:   DIRCHK Received 1:[%P1%] 2:[%P2%] 3:[%P3%]; Required 4:[%P4%] %TeeOUT%
set ERRMSG=DIRCHK Failed to find [%P1%%P2%\%P3%]; Required [%P4%]
set PSET=%P1%%P2%\%P3%
if %DBug% GTR 0  @echo SCRIPT:   DIRCHK checking for existence of [%PSET%] %TeeOUT%
if exist "%PSET%"  set RET=1
if %DBug% GTR 1  @echo SCRIPT:   DIRCHK File exists check returned [%RET%] %TeeOUT%
if 0 EQU %RET%  if 0 EQU %P4%  set RET=2
if %DBug% GTR 0  @echo SCRIPT:   DIRCHK Returning file status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:MKPROF
::REM Present choice to create missing Profile folder.  Called from 'NULDIR'.
::REM 'Required' parameter determines if failure to create is fatal (0).
setlocal
set RET=0
if %DBug% GTR 1  @echo SCRIPT:  MKPROF received 1:[%1] 2:[%2] 3:[%3]; Required 4:[%4] %TeeOUT%
::REM P1 = base path
set P1=%1
set P1=%P1:"=%
::REM P2 = Profile dir
set P2=%2
set P2=%P2:\=%
set P2=%P2:"=%
if NOT %P2%~==~  set P2=\%P2%
::REM P3 = check file
set P3=%3
set P3=%P3:"=%
::REM P4: Success is: 0 = not required; 1 = required
set P4=%4
```
```
::REM 'RET' is here used to store result of Choice selection.
set PSET=%P1%%P2%
if %DBug% GTR 1  @echo SCRIPT:  MKPROF Passing [%P3%] in [%PSET%]; Required [%P4%] %TeeOUT%
set ERRMSG=MKPROF Failed to create Profile [%PSET%]; Required [%P4%]
choice /C:YN /M "SCRIPT: Create the [%PSET%] profile (y) or Abort (n)"
set RET=%ERRORLEVEL%
if %DBug% GTR 1  @echo SCRIPT:  MKPROF entered choice (1=Yes, 2=No) [%RET%] %TeeOUT%
```
```
::REM now reset 'RET' from 'choice' to return subroutine status in proper range.
::REM Failed requirement to create Profile folder: Pre-emptively Aborting!
if 2 EQU %RET%  if 1 EQU %P4%  goto :ABORT
```
```
::REM Chose not to create Profile.  Not required; so normal failure return.
if 2 EQU %RET%  (
  set RET=0
  set ERRMSG=MKPROF Chose not to create Profile [%PSET%]; Required [%P4%]
  endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
  goto :EOF
)
```
```
::REM Reset 'RET' to signal Profile creation status
set RET=0
if %DBug% GTR 1  @echo SCRIPT: Chose to create profile [%P1%%P2%] %TeeOUT%
if %DBug% EQU 0  mkdir %PSET%
if exist "%PSET%\."  set RET=1
if %DBug% GTR 0  @echo SCRIPT:  MKPROF Returning status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:MOVES
::REM called from 'MOVPROF'
::REM Move current files to CurProf folder, then NextProf files as current ones.
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
setlocal
set RET=0
if %DBug% GTR 0  @echo SCRIPT:  MOVES received 1:[%1] 2:[%2] 3:[%3] 4:[%4]; Required 5:[%5] %TeeOUT%
::REM Parm1 = base path
set Parm1=%1
set Parm1=%Parm1:"=%
::REM Parm2 = CurProfile dir
set Parm2=%2
if not "%Parm2%"~==""~  set Parm2=\%Parm2:\=%
set Parm2=%Parm2:"=%
::REM Parm3 = check file
set Parm3=%3
set Parm3=%Parm3:"=%
::REM Parm4 = NextProfile dir
set Parm4=%4
if not %Parm4%~==""~  set P4=\%P4%
set Parm4=%Parm4:"=%
::REM Parm5 = Check file required (0=No,1=Yes)
set Parm5=%5
set Parm5=%Parm5:"=%
```
```
::REM Move current files to CurProf dir.
::REM See subroutine ":MV2PROF" for parameter definitions. Enclose strings in double quotes.
set PSET="%Parm1%" "%Parm2%" "%Parm3%" %Parm5%
if %DBug% GTR 1  @echo SCRIPT:  MV2PROF Passing [%PSET%] %TeeOUT%
call :MV2PROF %PSET%
set ERRMSG=MV2PROF Failed moving file [%Parm3%] to [%Parm1%] [%Parm2%]; Required [%Parm5%]
if %DBug% GTR 1  @echo SCRIPT:  MV2PROF Returning status [%RET%] %TeeOUT%
if 0 EQU %RET%  goto :ABORT
```
```
::REM Move from NextProf to current dir.
if %DBug% GTR 0  @echo SCRIPT:  MVFMPROF Moving [%Parm1%] [%Parm4%] [%Parm3%] %TeeOUT%
::REM See subroutine ":MVFMPROF" for parameter definitions. Enclose strings in double quotes.
set PSET="%Parm1%" "%Parm4%" "%Parm3%" %Parm5%
if %DBug% GTR 1  @echo SCRIPT:   MVFMPROF Passing [%PSET%] %TeeOUT%
call :MVFMPROF %PSET%
set ERRMSG=MVFMPROF Failed moving file [%Parm3%] from [%Parm1%]\[%Parm4%] to [%Parm5%] [%Parm2%]
if %DBug% GTR 1  @echo SCRIPT:  MVFMPROF Returning status [%RET%] %TeeOUT%
if 0 EQU %RET%  goto :ABORT
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:MV2PROF
::REM Called from 'MOVES'
::REM  Move files to CurProfile folder
setlocal
set RET=0
if %DBug% GTR 1  @echo SCRIPT:  MV2PROF received 1:[%1] 2:[%2] 3:[%3]; Required 4:[%4] %TeeOUT%
::REM P1 = base path
set P1=%1
set P1=%P1:"=%
::REM P2 = Profile dir
set P2=%2
set P2=%P2:\=%
set P2=%P2:"=%
if NOT %P2%~==~  set P2=\%P2%
::REM P3 = Check file
set P3=%3
set P3=%P3:"=%
::REM P4 = Check file required (0=No,1=Yes)
set P4=%4
set P4=%P4:"=%
```
```
set mvcmd=mv
```
```
::REM First DIRCHK that default dir file exists.
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
set PSET="%P1%" "" "%P3%" %P4%
if %DBug% GTR 1  @echo SCRIPT:   MV2PROF-DIRCHK Passing [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
set ERRMSG=MV2PROF-DIRCHK Failed to find current [%P1%\%P3%]; Required [%P4%]
if 0 EQU %RET%  goto :XMV2PROF
```
```
set PSET="%P1%\%P3%" "%P1%%P2%"
if %DBug% GTR 1  @echo SCRIPT:   MV2PROF Passing [%mvcmd%] cmd [%PSET%] %TeeOUT%
set ERRMSG=MV2PROF Failed moving [%PSET%]
if %DBug% GTR 0 (
   @echo SCRIPT:   MV2PROF - command tobe [%mvcmd% %PSET%] %TeeOUT%
   set RET=1
) else (
   @echo SCRIPT:   MV2PROF - command is [%mvcmd% %PSET%] %TeeOUT%
   %mvcmd% %PSET% 2>&1 %TeeOUT%
   set RET=%ERRORLEVEL%
   if %DBug% GTR 0 @echo SCRIPT:   MV2PROF - mv ERRORLEVEL [%RET%] %TeeOUT%
   set RET=0
   if exist "%P1%%P2%\%P3%"  set RET=1
)
if 0 EQU %RET%  (
   if %DBug% GTR 0 (
      @echo SCRIPT: %ERRMSG%.  Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      goto :XRN2PROF
   ) else (
      goto :ABORT
   )
)
if %DBug% GTR 1  @echo SCRIPT:   MV2PROF Returning "move file(s) to Profile" status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:XMV2PROF
if %DBug% GTR 1  @echo SCRIPT:   MV2PROF Returning "move file(s) to Profile" status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:MVFMPROF
::REM Called from 'MOVES'
::REM  Move files from NextProf folder to default dir
setlocal
set RET=0
if %DBug% GTR 1  @echo SCRIPT:  MVFMPROF received 1:[%1] 2:[%2] 3:[%3]; Required 4:[%4] %TeeOUT%
::REM P1 = base path
set P1=%1
set P1=%P1:"=%
::REM P2 = Profile dir
set P2=%2
set P2=%P2:\=%
set P2=%P2:"=%
if NOT %P2%~==~  set P2=\%P2%
::REM P3 = check file
set P3=%3
set P3=%P3:"=%
::REM P4 = Check file required (0=No,1=Yes)
set P4=%4
set P4=%P4:"=%
```
```
set mvcmd=mv
```
```
::REM First DIRCHK that Profile file exists.
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (returns 0).
set PSET="%P1%" "%P2%" "%P3%" %P4%
if %DBug% GTR 1  @echo SCRIPT:   MVFMPROF-DIRCHK Passing [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
set ERRMSG=MVFMPROF-DIRCHK Failed to find [%P1%%P2%\%P3%]; Required [%P4%]
if 0 EQU %RET%  goto :XMVFMPROF
```
```
if %DBug% GTR 1  @echo SCRIPT:   MVFMPROF Passing '%mvcmd%' cmd [%PSET%] %TeeOUT%
set PSET="%P1%%P2%\%P3%" "%P1%"
set ERRMSG=MVFMPROF Failed moving [%P3%] from [%P1%%P2%]
if %DBug% GTR 0 (
   @echo SCRIPT:   MVFMPROF - command tobe [%mvcmd% %PSET%] %TeeOUT%
   set RET=1
) else (
   @echo SCRIPT:   MVFMPROF - command is [%mvcmd% %PSET%] %TeeOUT%
   %mvcmd% %PSET% 2>&1 %TeeOUT%
   set RET=%ERRORLEVEL%
   if %DBug% GTR 0 @echo SCRIPT:   MVFMPROF - mv ERRORLEVEL [%RET%] %TeeOUT%
   set RET=0
   if exist "%P1%\%P3%"  set RET=1
)
if 0 EQU %RET%  (
   if %DBug% GTR 0 (
      @echo SCRIPT: %ERRMSG%.  Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      goto :XRN2PROF
   ) else (
      goto :ABORT
   )
)
if %DBug% GTR 1  @echo SCRIPT:   MVFMPROF Returning "moved file from Profile" status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:XMVFMPROF
if %DBug% GTR 1  @echo SCRIPT:   MVFMPROF Returning "moved file from Profile" status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:RENAMS
::REM called from 'MOVPROF' instead of 'move' subroutines.
::REM Rename Default folder to CurProf folder, then NextProf folder as Default.
::REM 1: base path, 2: Default dir, 3: CurProfile dir, 4: check file, 5: NextProfile dir
setlocal
set RET=0
if %DBug% GTR 0  @echo SCRIPT:  RENAMS received 1:[%1] 2:[%2] 3:[%3] 4:[%4] 5:[%5] %TeeOUT%
::REM Parm1 = base path
set Parm1=%1
set Parm1=%Parm1:"=%
::REM Parm2 = Default dir
set Parm2=%2
set Parm2=%Parm2:\=%
set Parm2=%Parm2:"=%
::REM Parm3 = CurProfile dir
set Parm3=%3
set Parm3=%Parm3:\=%
set Parm3=%Parm3:"=%
::REM Parm4 = check file
set Parm4=%4
set Parm4=%Parm4:"=%
::REM Parm5 = NextProfile dir
set Parm5=%5
set Parm5=%Parm5:\=%
set Parm5=%Parm5:"=%
```
```
::REM Rename current (default) folder to CurProf folder.
::REM See subroutine ":RN2PROF" for parameter definitions. Enclose strings in double quotes.
::REM 1: Base path, 2: Src dir, 3: Check file, 4: Dest dir
set PSET="%Parm1%" "%Parm2%" "%Parm4%" "%Parm3%"
if %DBug% GTR 1  @echo SCRIPT:  RENAMS-RN2PROF Passing [%PSET%] %TeeOUT%
call :RN2PROF %PSET%
set ERRMSG=RENAMS-RN2PROF Failed renaming folder [%Parm2%] with [%Parm4%] to folder [%Parm3%]
if %DBug% GTR 1  @echo SCRIPT:  RN2PROF Returning status [%RET%] %TeeOUT%
if 0 EQU %RET%  (
   if %DBug% GTR 0 (
      @echo SCRIPT: %ERRMSG%.  Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      goto :XRN2PROF
   ) else (
      goto :ABORT
   )
)
```
```
::REM Rename from NextProf dir to current (default) dir.
::REM See subroutine ":RNFMPROF" for parameter definitions. Enclose strings in double quotes.
::REM 1: Base path, 2: Source (Next Prof) dir, 3: Check file, 4: Dest (Default) dir
set PSET="%Parm1%" "%Parm5%" "%Parm4%" "%Parm2%"
if %DBug% GTR 1  @echo SCRIPT:  RENAMS-RNFMPROF Passing [%PSET%] %TeeOUT%
call :RNFMPROF %PSET%
set ERRMSG=RENAMS-RNFMPROF Failed renaming folder [%Parm5%] with [%Parm4%] to [%Parm1%]\[%Parm2%]
if %DBug% GTR 1  @echo SCRIPT:  RNFMPROF Returning status [%RET%] %TeeOUT%
if 0 EQU %RET%  (
   if %DBug% GTR 0 (
      @echo SCRIPT: %ERRMSG%.  Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      goto :XRN2PROF
   ) else (
      goto :ABORT
   )
)
if %DBug% GTR 1  @echo SCRIPT:  RENAMS of [%1] [%2] [%3] [%4] [%5] returning status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:RN2PROF
::REM Called from 'RENAMS'
::REM Rename current folder to CurProf folder.
::REM 1: base path, 2: Src dir, 3: Check file, 4: Dest dir
setlocal
set RET=0
if %DBug% GTR 1  @echo SCRIPT:  RN2PROF received 1:[%1] 2:[%2] 3:[%3] 4:[%4] %TeeOUT%
::REM P1 = base path
set P1=%1
set P1=%P1:"=%
::REM P2 = Source dir
set P2=%2
set P2=%P2:\=%
set P2=%P2:"=%
if NOT %P2%~==~  set P2=\%P2%
::REM P3 = check file
set P3=%3
set P3=%P3:"=%
::REM P4 = Dest dir
set P4=%4
set P4=%P4:\=%
set P4=%P4:"=%
```
```
set rncmd=ren
```
```
if %DBug% GTR 1  @echo SCRIPT:   RN2PROF Received 1:[%P1%] 2:[%P2%] 3:[%P3%] 4:[%P4%] %TeeOUT%
::REM First DIRCHK that file in Source (default) dir exists.
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
set PSET="%P1%" "%P2%" "%P3%" 1
if %DBug% GTR 1  @echo SCRIPT:   RN2PROF-DIRCHK Passing [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
set ERRMSG=RN2PROF-DIRCHK Failed to find current [%PSET%]; Required [1]
if 0 EQU %RET%  (
   if %DBug% GTR 0 (
      @echo SCRIPT: %ERRMSG%.  Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      goto :XRN2PROF
   ) else (
      goto :ABORT
   )
)
```
```
if %DBug% GTR 1  @echo SCRIPT:   RN2PROF-DIRCHK found required current [%P1%\Data\%P3%]. Proceeding ... %TeeOUT%
::REM Next DIRCHK that Dest (Current Profile) dir does not exist.
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
set PSET="%P1%" "%P4%" "." 0
if %DBug% GTR 1  @echo SCRIPT:   RN2PROF-DIRCHK Passing [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
set ERRMSG=RN2PROF-DIRCHK Found existing CurProf dir [%PSET%]; Required [0]
::REM Returns 0 when dir/file not found and 2 when not required either; which is what we want here.
::REM  1= dir present, which is fatal for renaming.
if 1 EQU %RET%  (
   if %DBug% GTR 0 (
      @echo SCRIPT: %ERRMSG%.  Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      set RET=0
      goto :XRN2PROF
   ) else (
      goto :ABORT
   )
)
```
```
if %DBug% GTR 1  @echo SCRIPT:   RN2PROF-DIRCHK Did not find existing CurProf dir [%P1%\%P4% "."]. Proceeding ... %TeeOUT%
set PSET="%P1%%P2%" "%P4%"
set ERRMSG=RN2PROF Failed renaming [%PSET%]
if %DBug% GTR 1  @echo SCRIPT:   RN2PROF-RN cmd Received [%PSET%] %TeeOUT%
if %DBug% GTR 0 (
   @echo SCRIPT:   RN2PROF - command tobe [%rncmd% %PSET%] %TeeOUT%
   set RET=1
) else (
   @echo SCRIPT:   RN2PROF - command is [%rncmd% %PSET%] %TeeOUT%
   %rncmd% %PSET% 2>&1 %TeeOUT%
   set RET=%ERRORLEVEL%
   if %DBug% GTR 0 @echo SCRIPT:   RN2PROF - rn ERRORLEVEL [%RET%] %TeeOUT%
   set RET=0
   if exist "%P1%\%P4%\%P3%"  set RET=1
)
```
```
:XRN2PROF
if %DBug% GTR 1  @echo SCRIPT:   RN2PROF Rename of [%P2%] to [%P1%]\[%P4%] returning status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:RNFMPROF
::REM Called from 'MOVES'
::REM  Move files from NextProf folder to default dir
setlocal
set RET=0
if %DBug% GTR 1  @echo SCRIPT:  RNFMPROF received 1:[%1] 2:[%2] 3:[%3] 4:[%4] %TeeOUT%
::REM P1 = base path
set P1=%1
set P1=%P1:"=%
::REM P2 = Source (Next Prof) dir
set P2=%2
set P2=%P2:\=%
set P2=%P2:"=%
if NOT %P2%~==~  set P2=\%P2%
::REM P3 = check file
set P3=%3
set P3=%P3:"=%
::REM P4 = Dest (Default) dir
set P4=%4
set P4=%P4:\=%
set P4=%P4:"=%
```
```
set rncmd=ren
```
```
if %DBug% GTR 1  @echo SCRIPT:   RNFMPROF Received 1:[%P1%] 2:[%P2%] 3:[%P3%] 4:[%P4%] %TeeOUT%
::REM First DIRCHK that check file exists in Source (NextProf) Profile.
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (returns 0).
set PSET="%P1%" "%P2%" "%P3%" 1
if %DBug% GTR 1  @echo SCRIPT:   RNFMPROF-DIRCHK Passing [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
set ERRMSG=RNFMPROF-DIRCHK Failed to find [%P1%\%P2%\%P3%]; Required [1]
if 0 EQU %RET%  (
   if %DBug% GTR 1 (
      @echo SCRIPT:   %ERRMSG%. %TeeOUT%
      @echo SCRIPT:   Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      goto :XRNFMPROF
   ) else (
      goto :ABORT
   )
)
```
```
if %DBug% GTR 1  @echo SCRIPT:   RNFMPROF-DIRCHK Found required file [%P1%\%P2%\%P3%]. Proceeding ... %TeeOUT%
::REM Next DIRCHK that check file does NOT exist in Dest (Default) dir.
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
set PSET="%P1%" "%P4%" "%P3%" 0
if %DBug% GTR 1  @echo SCRIPT:   RNFMPROF-DIRCHK Passing [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
set ERRMSG=RNFMPROF-DIRCHK Unexpected existing check file in dir [%P1% %P4% "%P3%"]; Required [0]
::REM Returns 0 when dir/file not found and 2 when not required either; which is what we want here.
::REM  1= file is present, which means default is not empty and is fatal for renaming.
if 1 EQU %RET%  (
   if %DBug% GTR 1 (
      @echo SCRIPT:   %ERRMSG%. %TeeOUT%
      @echo SCRIPT:   Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      set RET=0
   ) else (
      goto :ABORT
   )
)
```
```
if %DBug% GTR 1  @echo SCRIPT:   RNFMPROF-DIRCHK Did not unexpectedly find check file in dir [%P1% %P4% "%P3%"]. Proceeding ... %TeeOUT%
set ERRMSG=RNFMPROF Failed renaming to [%P4%] from [%P1%]\[%P2%]
if %DBug% GTR 1  @echo SCRIPT:   RNFMPROF-RN cmd Received [%P1%\%P2%] [%P4%] %TeeOUT%
set ERRMSG=RNFMPROF Failed renaming [%P4%] from [%P1%]\[%P2%]
set PSET="%P1%%P2%" "%P4%"
if %DBug% GTR 0 (
   @echo SCRIPT:   RNFMPROF - command tobe [%rncmd% %PSET%] %TeeOUT%
   set RET=1
) else (
   @echo SCRIPT:   RNFMPROF - command is [%rncmd% %PSET%] %TeeOUT%
   %rncmd% %PSET% 2>&1 %TeeOUT%
   set RET=%ERRORLEVEL%
   if %DBug% GTR 0 @echo SCRIPT:   RNFMPROF - rn ERRORLEVEL [%RET%] %TeeOUT%
   set RET=0
   if exist "%P1%\%P4%\%P3%"  set RET=1
)
```
```
:XRNFMPROF
if %DBug% GTR 1  @echo SCRIPT:   RNFMPROF Rename of [%P2%] to [%P1%]\[%P4%] returning status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF
```
```
:HELP
@echo SCRIPT: %ERRMSG%. %TeeOUT%
@echo SCRIPT: Desired Profile cannot be current one [%CurProf%]. %TeeOUT%
@echo SCRIPT: Choose the Game Profile to become the new 'current game'. %TeeOUT%
@echo SCRIPT: Recognizes only one of the following valid parameters: %TeeOUT%
set X=0
for %%z in (%ProfileList%) do CALL :PARMLST %%z
choice /C:1230 /M "SCRIPT: Enter nr of desired Game Profile (1-%X%) or 0=Exit"
goto :PARM_%ERRORLEVEL%
```
```
:PARMLST
set /a X+=1
@echo SCRIPT: %X%: %1 %TeeOUT%
goto :EOF
```
```
:PARM_1
set NextProf=Game
goto :PARMCHK
```
```
:PARM_2
set NextProf=MultiMerge
goto :PARMCHK
```
```
:PARM_3
set NextProf=Test
goto :PARMCHK
```
```
:PARM_255
@echo SCRIPT: Invalid 'choice' argument/option. %TeeOUT%
goto :DONE
```
```
:PARM_0
goto :DONE
```
```
:ABORT
@echo SCRIPT: %ERRMSG%. %TeeOUT%
@echo SCRIPT: Files may be out of sync.  Aborting! %TeeOUT%
```
```
:DONE
@echo SCRIPT: Terminated at [%Date% %Time%]. %TeeOUT%
pause
popd
endlocal
exit
```