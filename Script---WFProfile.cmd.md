@echo off
::REM v1.1 Adds some additional checks and messages to confirm moves/renames worked correctly.
::REM Renames "BashINI-" folders to "GPrfINI-" in "Users" to more accurately reflect
::REM   contents as "Game Profile INI" files.  Actually unrelated to Bash.
::REM   If these folders exist, manually rename before running this version.

::REM This script is public domain.  It works as designed for the original author.
::REM Reference document:
::REM  "Windows NT Shell Scripting" by Tim Hill, McMillan Technical Publishing, ©1998; ISBN: 1-57870-047-7
::REM Everything that needs to be editted are grouped together under the ':INIT' label.
::REM Use at your own risk.  Make backups.  No support or warranty is offered.
::REM Run from the Windows "command prompt" line or a shortcut with the command line:
::REM   "%comspec% /k <path>\WFProfile.cmd".
::REM Note: Only the first 6 chars of ':Label' names are significant in MS-DOS.
::REM   Does not apply to Windows CMD shell.  Max line length is 8191 in WinXP or later.
::REM 'tee' is an (optional) GnuWin32 version of the Unix utility.
::REM   It directs output to both the console (screen) and the designated file simultaneously.
::REM   It is a separate install and available for free from [http://gnuwin32.sourceforge.net/].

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
setlocal
cls
:: Check for necessary Windows version so script works correctly.
set ERRMSG=This version of Windows is not supported
if not %OS%~==Windows_NT~  goto :ABORT

:INIT
set ERRMSG=INIT Unexpected error
::REM DBug: 0-2; "> zero" displays more detailed messages, but doesn't actually execute commands.
::REM DBug: "> 1" causes normally fatal condition results to be ignored so testing continues.
set DBug=0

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

::REM These 'profile' names must be space separated and not have any spaces embedded in their names.
set ProfileList=Game MultiMerge Test

::REM ===================================================
::REM Shouldn't need to change anything below this point.
set RET=0
set CurProf=
set ChkCntr=0
set SetCntr=0

::REM 'tee' directs output to both the console (screen) and the designated file simultaneously.
::REM This tests for it in the command path and only uses it if found.  Otherwise output only gets displayed.
set TeeOUT=
set logfile=%0.log
set logfile=%logfile:"=%
@echo SCRIPT: Starting logfile [%logfile%] at [%Date% %Time%] | tee %logfile%
for /F %%z in ('FINDSTR /B /C:SCRIPT: %logfile%') do if not %%z~==~  goto :GotTEE
if %TeeOUT%~==~  goto :MAIN

:GotTEE
set TeeOUT=^| tee -a %logfile%
::REM var may have a space appended; must be placed on the right of a relational number test.
if 0 LSS %DBug%  @echo SCRIPT: Setting to "appending TeeOUT with pipe"

:MAIN
set ERRMSG=MAIN Unexpected error
@echo SCRIPT: DBug level currently [%DBug%].  (Other than '0' does nothing actual.) %TeeOUT%

:CURDATA
::REM Check for missing 'Data' profile; that must be the current one.
pushd %sOblivionPath%
set ERRMSG=CURDATA Failed to identify existing DATA folder for PUSHD
if not exist "%sOblivionPath%\Data\."  goto :ABORT

::REM As long as each CALL returns "RET=1", assume everything is in sync.
for %%z in (%ProfileList%) do if not exist "%sOblivionPath%\Data-%%z\."  set CurProf=%%z
if not %CurProf%~==~  call :CURRPROF %CurProf%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=PROCEED Failed to identify existing profile by absence of any Data folder
if 1 LSS %DBug%  @echo SCRIPT: CURDATA-CURRPROF returned [%RET%] %TeeOUT%
if 0 EQU %RET%  goto :ABORT

@echo SCRIPT: Current Profile identified as [%CurProf%] %TeeOUT%
@echo .  %TeeOUT%

::REM Parameter 1: Mandatory desired predefined profile name
set NextProf=%1
set ERRMSG=No 'Desired Profile' parameter passed
if %NextProf%~==~  goto :HELP

:PARMCHK
set ERRMSG=PARMCHK Invalid desired profile name [%NextProf%].  Case sensitive (medial case) names.
for %%z in (%ProfileList%) do if %NextProf%~==%%z~  if NOT %CurProf%~==%NextProf%~  goto :NEWPROF
goto :HELP

:NEWPROF
::REM "NextProf" will become the new Default location profile.
set PSET="%sOblivionPath%" "Data-%NextProf%" "FalloutNV.esm" 1
if 0 LSS %DBug%  @echo SCRIPT: NEWPROF Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
::REM ERRMSG returned from CEHCKS has status
set ERRMSG=NEW-PROF-CHECKS %ERRMSG%
set RETMSG=NEWPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check

@echo SCRIPT: NextProf [%NextProf%] confirmed as valid. %TeeOUT%
if 0 LSS %DBug%  if ""=="%TeeOUT:|=%"  pause

set ERRMSG=Having both Current [%CurProf%] and Next [%NextProf%] Profiles the same is fatal
if %CurProf%~==%NextProf%~  goto :ABORT

@echo SCRIPT: Preparing to switch from [%CurProf%] to [%NextProf%] as working Profile. %TeeOUT%
@echo . %TeeOUT%

:CHKPROF
::REM Umbrella process informing files and folders to check prior to action.
::REM Verify current profile has required files and sub-folder is empty for all files before moving anything.
::REM See subroutine ":CHECKS" for parameter definitions. Enclose strings in double quotes.
@echo SCRIPT: CHKPROF Starting pre-op validation of related files and folders. %TeeOUT%
set RET=0

::REM Check that default files (Current) Profile destination dir is empty.
@echo SCRIPT: CHKPROF Verifying "BPlugins-Current Profile" destination dir is empty. %TeeOUT%
::REM check file "required=0" means "missing" is intended result (= success, i.e. empty).
::REM DIRCHK returns "2" in that instance, which is translated to CHECKS status=1.
set PSET="%sLocalAppDataPath%" "BPlugins-%CurProf%" "plugins.txt" 0
if 0 LSS %DBug%  @echo SCRIPT: CHKPROF Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check

::REM Check for expected files in desired (Next) Profile
@echo SCRIPT: CHKPROF Verifying "BPlugins-Next Profile" dir has expected file. %TeeOUT%
set PSET="%sLocalAppDataPath%" "BPlugins-%NextProf%" "plugins.txt" 1
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
@echo . %TeeOUT%

::REM Check that default files (Current) Profile destination BAIN dir is empty.
@echo SCRIPT: CHKPROF Verifying "BAIN-Current Profile" destination dir is empty. %TeeOUT%
::REM check file "required=0" means "missing" is intended result (= success, i.e. empty).
::REM DIRCHK returns "2" in that instance, which is translated to CHECKS status=1.
set PSET="%sInstallersData%" "BAIN-%CurProf%" "installers.dat" 0
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check

::REM Check for expected BAIN files in desired (Next) Profile
@echo SCRIPT: CHKPROF Verifying "BAIN-Next Profile" dir has expected file. %TeeOUT%
set PSET="%sInstallersData%" "BAIN-%NextProf%" "installers.dat" 1
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
@echo . %TeeOUT%

::REM Check that default Bash Table files (Current) Profile destination dir is empty.
@echo SCRIPT: CHKPROF Verifying "Bash Table-Current Profile" destination dir is empty. %TeeOUT%
::REM check file "required=0" means "missing" is intended result (= success, i.e. empty).
::REM DIRCHK returns "2" in that instance, which is translated to CHECKS status=1.
set PSET="%sBashModData%" "BTable-%CurProf%" "table.dat" 0
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check

::REM Check for expected Bash Table files in desired (Next) Profile
@echo SCRIPT: CHKPROF Verifying "Bash Table-Next Profile" dir has expected file. %TeeOUT%
set PSET="%sBashModData%" "BTable-%NextProf%" "table.dat" 1
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
@echo . %TeeOUT%

::REM Check that default GPrfINI files (Current) Profile destination dir is empty.
@echo SCRIPT: CHKPROF Verifying "GPrfINI-Current Profile" destination dir is empty. %TeeOUT%
::REM check file "required=0" means "missing" is intended result (= success, i.e. empty).
::REM DIRCHK returns "2" in that instance, which is translated to CHECKS status=1.
set PSET="%sUserGamePath%" "GPrfINI-%CurProf%" "*.ini" 0
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check

::REM Check for expected GPrfINI files in desired (Next) Profile
@echo SCRIPT: CHKPROF Verifying "GPrfINI-Next Profile" dir has expected file. %TeeOUT%
set PSET="%sUserGamePath%" "GPrfINI-%NextProf%" "*.ini" 1
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
@echo . %TeeOUT%

::REM Check that default Bash Set files (Current) Profile destination dir is empty.
@echo SCRIPT: CHKPROF Verifying "Bash Set-Current Profile" destination dir is empty. %TeeOUT%
::REM check file "required=0" means "missing" is intended result (= success, i.e. empty).
::REM DIRCHK returns "2" in that instance, which is translated to CHECKS status=1.
set PSET="%sUserGamePath%" "BashSet-%CurProf%" "bash*.dat" 0
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check

::REM Check for expected Bash Set files in desired (Next) Profile
@echo SCRIPT: CHKPROF Verifying "Bash Set-Next Profile" dir has expected file. %TeeOUT%
set PSET="%sUserGamePath%" "BashSet-%NextProf%" "bash*.dat" 1
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
@echo . %TeeOUT%

::REM Taglist extension changed over time.  YAML version is latest.  Treated as 'not required'.
::REM Check that default Bash Taglist files (Current) Profile destination dir is empty.
@echo SCRIPT: CHKPROF Verifying "Bash Taglist-Current Profile" destination dir is empty. %TeeOUT%
::REM check file "required=0" means "missing" is intended result (= success, i.e. empty).
::REM DIRCHK returns "2" in that instance, which is translated to CHECKS status=1.
set PSET="%sTAGLPath%" "Taglist-%CurProf%" "taglist.*" 0
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check

::REM Check for expected Bash Taglist files in desired (Next) Profile
@echo SCRIPT: CHKPROF Verifying "Bash Taglist-Next Profile" dir has expected file. %TeeOUT%
set PSET="%sTAGLPath%" "Taglist-%NextProf%" "taglist.*" 0
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
@echo . %TeeOUT%

::REM Check that default Data files (Current) Profile destination dir doesn't exist.
@echo SCRIPT: CHKPROF Verifying "Data-Current Profile" destination dir doesn't exist. %TeeOUT%
::REM Renaming Data folders instead of moving them.
::REM Can't use NULDIR as it creates missing "required" folders.  CURPDIR is more bare-bones.
::REM In this instance: if folder exists, test has failed and RET=0.
::REM 1: Profile dir ; Data path is always "%sOblivionPath%"
set PSET=%sOblivionPath%\Data-%CurProf%
set ERRMSG=Failed CHKPROF-CURPDIR for [%PSET%].  Cannot proceed
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CURPDIR "%PSET%"
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set RETMSG=CHKPROF-CURPDIR %RETMSG%; returned [%RET%]
@echo SCRIPT:  %RETMSG% %TeeOUT%
if 1 EQU %RET%  (
   @echo SCRIPT: CHKPROF-CURPDIR as expected folder [Data-%CurProf%] doesn't exist.  Proceeding ... %TeeOUT%
) else (
   set ERRMSG=CHKPROF-CURPDIR unexpectedly folder [Data-%CurProf%] does exist
   goto :ABORT
)

::REM Check for expected Data files in desired (Next) Profile
@echo SCRIPT: CHKPROF Verifying "Data-Next Profile" dir has expected file. %TeeOUT%
set PSET="%sOblivionPath%" "Data-%NextProf%" "FalloutNV.esm" 1
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
@echo . %TeeOUT%

::REM Check that default Saves files (Current) Profile destination dir doesn't exist.
@echo SCRIPT: CHKPROF Verifying "Saves-Current Profile" destination dir doesn't exist. %TeeOUT%
::REM Renaming Save folders instead of moving them.
::REM Can't use NULDIR as it creates missing "required" folders.  CURPDIR is more bare-bones.
::REM In this instance: if folder exists, test has failed and RET=0.
::REM 1: Profile dir ; Saves path is always "%sUserGamePath%"
set PSET=%sUserGamePath%\Saves-%CurProf%
set ERRMSG=Failed CURPDIR for [%PSET%].  Cannot proceed
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CURPDIR "%PSET%"
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set RETMSG=CHKPROF-CURPDIR %RETMSG%; returned [%RET%]
@echo SCRIPT:  %RETMSG% %TeeOUT%
if 1 EQU %RET%  (
   @echo SCRIPT: CHKPROF-CURPDIR as expected folder [Saves-%CurProf%] doesn't exist.  Proceeding ... %TeeOUT%
) else (
   set ERRMSG=CHKPROF-CURPDIR unexpectedly folder [Saves-%CurProf%] does exist
   goto :ABORT
)

::REM Check for expected Saves files in desired (Next) Profile
@echo SCRIPT: CHKPROF Verifying "Saves-Next Profile" dir has expected file. %TeeOUT%
set PSET="%sUserGamePath%" "Saves-%NextProf%" "*.fos" 1
if 0 LSS %DBug%  @echo SCRIPT: Checking [%PSET%] %TeeOUT%
call :CHECKS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed CHKPROF-CHECKS for [%PSET%].  Cannot proceed
set RETMSG=CHKPROF-CHECKS for [%PSET%] returned [%RET%]
call :RETRESULT Check
::REM Only counting 'sets' of folders being switched; not their contents.
set /A ChkCntr=%ChkCntr%+1
@echo . %TeeOUT%

@echo SCRIPT: Completed validation of [%ChkCntr%] related files and folders; ready to commit actions. %TeeOUT%
@echo SCRIPT: Last chance to {Ctrl+C} cancel if anything does not look right ... %TeeOUT%
pause

@echo SCRIPT: Proceeding to MOVPROF ... %TeeOUT%
@echo . %TeeOUT%

:MOVPROF
::REM Umbrella process informing files and folders on which to take action.
::REM Move current files to CurProf folder, then NextProf files as current ones.
::REM See subroutine ":MOVES" for parameter definitions. Enclose strings in double quotes.
@echo SCRIPT: MOVPROF Commencing actions on related files and folders. %TeeOUT%
set RET=0

::REM BPlugins has two sets of file patterns: "Plugins.*", "NVDLCList.*".
@echo SCRIPT: MOVPROF Moving "plugins.*" files between "BPlugins" folders. %TeeOUT%
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sLocalAppDataPath%" "BPlugins-%CurProf%" "plugins.*" "BPlugins-%NextProf%" 1
if 0 LSS %DBug%  @echo SCRIPT: MOVPROF Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move

::REM BPlugins has two sets of file patterns: "Plugins.*", "NVDLCList.*".
@echo SCRIPT: MOVPROF Moving "NVDLCList.*" files between "BPlugins" folders. %TeeOUT%
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sLocalAppDataPath%" "BPlugins-%CurProf%" "NVDLCList.*" "BPlugins-%NextProf%" 0
if 0 LSS %DBug%  @echo SCRIPT: MOVPROF Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1

::REM BAIN "Bash" subfolder has two sets of files matching one pattern: "Installers.dat", "Converters.dat".
@echo SCRIPT: MOVPROF Moving "*.dat" files between "BAIN" folders. %TeeOUT%
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sInstallersData%" "BAIN-%CurProf%" "*.dat" "BAIN-%NextProf%" 1
if 0 LSS %DBug%  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1

::REM BTable has one file: "table.dat".
@echo SCRIPT: MOVPROF Moving "table.dat" file between "BTable" folders. %TeeOUT%
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sBashModData%" "BTable-%CurProf%" "table.dat" "BTable-%NextProf%" 1
if 0 LSS %DBug%  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1

::REM GPrfINI has two sets of files matching one pattern: "Fallout*.ini", "Geck*.ini".
@echo SCRIPT: MOVPROF Moving "*.ini" files between "GPrfINI" folders. %TeeOUT%
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sUserGamePath%" "GPrfINI-%CurProf%" "*.ini" "GPrfINI-%NextProf%" 1
if 0 LSS %DBug%  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1

::REM BashSet has two sets of files matching one pattern: "BashSetting.dat", "BashLoadOrders.dat".
@echo SCRIPT: MOVPROF Moving "*.dat" files between "BashSet" folders. %TeeOUT%
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sUserGamePath%" "BashSet-%CurProf%" "bash*.dat" "BashSet-%NextProf%" 1
if 0 LSS %DBug%  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1

::REM Taglist set has one file pattern: "taglist.*"
@echo SCRIPT: MOVPROF Moving "taglist.*" files between "Taglist" folders. %TeeOUT%
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
set PSET="%sTAGLPath%" "Taglist-%CurProf%" "taglist.*" "Taglist-%NextProf%" %REQTAGL%
if 0 LSS %DBug%  @echo SCRIPT: MOVES Passing [%PSET%] %TeeOUT%
call :MOVES %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=Failed MOVPROF-MOVES for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-MOVES for [%PSET%] returned [%RET%]
call :RETRESULT Move
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1

:DIREN
::REM DATA has many subfolder and file patterns, requiring "renaming" folder instead of "moving" files.
@echo SCRIPT: MOVPROF Renaming between "Data" Profile folders. %TeeOUT%
::REM 1: base path, 2: Default dir, 3: CurProfile dir, 4: check file, 5: NextProfile dir
set PSET="%sOblivionPath%" "Data" "Data-%CurProf%" "FalloutNV.esm" "Data-%NextProf%"
if 0 LSS %DBug%  @echo SCRIPT: RENAMS Passing [%PSET%] %TeeOUT%
call :RENAMS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=MOVPROF-DIREN-RENAMS Failed for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-DIREN-RENAMS for [%PSET%] returned [%RET%]
call :RETRESULT Rename
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1

::REM SAVES has many subfolder and file patterns, requiring "renaming" folder instead of "moving" files.
@echo SCRIPT: MOVPROF Renaming between "Saves" Profile folders. %TeeOUT%
::REM 1: base path, 2: Default dir, 3: CurProfile dir, 4: check file, 5: NextProfile dir
set PSET="%sUserGamePath%" "Saves" "Saves-%CurProf%" "*.fos" "Saves-%NextProf%"
if 0 LSS %DBug%  @echo SCRIPT: RENAMS Passing [%PSET%] %TeeOUT%
call :RENAMS %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=MOVPROF-DIREN-RENAMS Failed for [%PSET%].  Cannot proceed
set RETMSG=MOVPROF-DIREN-RENAMS for [%PSET%] returned [%RET%]
call :RETRESULT Rename
::REM Only counting 'sets' of folders being switched; not their contents.
set /A SetCntr=%SetCntr%+1

@echo SCRIPT: Completed MOVPROF action on [%SetCntr%] related files and folders. %TeeOUT%
set ERRMSG=Number of sets moved [%SetCntr%] NOT equal to number checked [%ChkCntr%]
if %SetCntr% NEQ %ChkCntr%  goto :ABORT

@echo SCRIPT: Number of sets moved [%SetCntr%] equal number checked [%ChkCntr%].  Success! %TeeOUT%
if 0 LSS %DBug%  (
   @echo SCRIPT: DBug level [%DBug%] prevented any actual execution. Check log carefully for errors. %TeeOUT%
   @echo SCRIPT: Search for "Faking" and "Failed" lines. %TeeOUT%
)
@echo SCRIPT: MAIN procedure done. %TeeOUT%
goto :DONE

::REM === Subroutines follow ===

:RETRESULT
::REM Standardized result report.
::REM 1: Action causing result (Check, Move, Rename)
set PActn=%1
if ""=="%PActn%"  set PActn=Unspecified action
if ""=="%RETMSG%"  set RETMSG=%ERRMSG%
if 0 LSS %DBug%  (
   @echo SCRIPT: %RETMSG% %TeeOUT%
   if ""=="%TeeOUT:|=%"  pause
)
::REM When returned from being substituted on an 'endlocal' line, tunnelled var has a space appended.
::REM Consequently, RET var must be placed on the right side of a numerical relational condition test.
::REM ABORT displays ERRMSG.
if 0 EQU %RET%  goto :ABORT

@echo SCRIPT: RETRESULT - Successful "%PActn%" for [%PSET%]. %TeeOUT%
@echo . %TeeOUT%
goto :EOF

:CURRPROF
::REM Default location profile is "Data", and assumed to have been renamed from "CurProf".
::REM 1: current profile name
setlocal
set RET=0
set P1=%1
if not %DBug%~==~  @echo SCRIPT: CURRPROF Checking for identity of current profile [%P1%]. %TeeOUT%
set ERRMSG= Failed to get CurProf parameter [%P1%]
if ""=="%CurProf%"  goto :ABORT

set ERRMSG=Unexpectedly found Current Profile folder [%sOblivionPath%\Data-%P1%\]
if exist "%sOblivionPath%\Data-%P1%\."  (
   goto :ABORT
) else (
   set RET=1
)

if 1 LSS %DBug%  @echo SCRIPT: CURRPROF returning [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF

:CHECKS
::REM Subroutine validating passed files and folders thru individual subroutines.
::REM Called from 'CHKPROF'.
::REM 1: base path, 2: Profile dir, 3: check file, 4: Success is: 0 = not required; 1 = required
::REM 'Required' parameter determines if missing file is fatal (0).
setlocal
set RET=0
if 1 LSS %DBug%  @echo SCRIPT:  CHECKS received 1:[%1] 2:[%2] 3:[%3]; Required 4:[%4] %TeeOUT%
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

::REM Check for target file presence in parameter dir.
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
set PSET="%Parm1%" "%Parm2%" "%Parm3%" %Parm4%
if 1 LSS %DBug%  @echo SCRIPT:  CHECKS-DIRCHK for target file presence in parameter dir [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
::REM ERRMSG currently contains result message from DIRCHK
::REM DIRCHK return of 2 = file not found in parameter dir and not required
@echo SCRIPT:  CHECKS-DIRCHK %ERRMSG% returning [%RET%] %TeeOUT%
if 2 EQU %RET%  (
   @echo SCRIPT:  CHECKS-DIRCHK Dir is empty, as expected. %TeeOUT%
   set RET=1
)
if 1 EQU %RET%  goto :XCHECKS

::REM File not found; does dir exist?
if 1 LSS %DBug%  (
   @echo SCRIPT:  CHECKS-DIRCHK %ERRMSG%. %TeeOUT%
   @echo SCRIPT:  CHECKS Proceeding to NULDIR check for "required" existing dir ... %TeeOUT%
)
::REM See subroutine ":NULDIR" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: check file, 4: Success is: 0 = not required; 1 = required
set PSET="%Parm1%" "%Parm2%" "." 1
if 1 LSS %DBug%  @echo SCRIPT:  CHECKS-NULDIR for parameter dir [%PSET%] %TeeOUT%
call :NULDIR %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
::REM ERRMSG returned from NULDIR contains status
if 1 LSS %DBug%  @echo SCRIPT:  CHECKS-NULDIR Returned [%ERRMSG%] status [%RET%] %TeeOUT%

:XCHECKS
::REM if 1 LSS %DBug%  (
::REM    @echo SCRIPT:  CHECKS %ERRMSG% status [%RET%]. %TeeOUT%
::REM )
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF

:NULDIR
::REM Check for existence of empty parameter Profile dir.  Called from 'CHECKS'.
::REM 'Required' parameter determines if missing/occupied dir is fatal (0) to calling routine.
::REM 1: base path, 2: Profile dir, 3: check file, 4: Success is: 0 = not required; 1 = required
setlocal
set RET=0
if 1 LSS %DBug%  @echo SCRIPT:  NULDIR received 1:[%1] 2:[%2] 3:[%3]; Required 4:[%4] %TeeOUT%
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

::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
::REM With 'required' = 0, dir failure is non-fatal and permitted.
::REM 'MKPROF' handles Aborting if needed.
set PSET="%P1%" "%P2%" "." 1
if 1 LSS %DBug%  @echo SCRIPT:   NULDIR-DIRCHK Check for existing parameter dir [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
::REM ERRMSG returned from DIRCHK contains status
@echo SCRIPT:   NULDIR-DIRCHK %ERRMSG% status [%RET%] %TeeOUT%
::REM When 'required', must create dir.
if 0 EQU %RET%  (
   @echo SCRIPT: %ERRMSG%. %TeeOUT%
   set PSET="%P1%" "%P2%" "" 1
   if 1 LSS %DBug%  @echo SCRIPT:   NULDIR-MKPROF Choice to create parameter dir [%PSET%] %TeeOUT%
   call :MKPROF %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
   set RET=%RET:~0,1%
::REM ERRMSG returned from MKPROF contains status
   if 1 LSS %DBug%  @echo SCRIPT:   NULDIR-MKPROF %ERRMSG% status [%RET%] %TeeOUT%
) else (
   if 1 LSS %DBug%  @echo SCRIPT:   NULDIR-DIRCHK parameter dir already exists: status [%RET%] %TeeOUT%
)
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF

:CURPDIR
::REM Used for both "Data" and "Saves" profile folders.
::REM Current profile folder is assumed to have been renamed from saved "CurProf".
::REM Parameter Folder should not exist, or "rename" will fail.
::REM In this instance: if folder exists, test has failed and RET=0.
::REM 1: profile folder path to be tested
setlocal
set RET=0
set P1=%1
set P1=%P1:"=%
if 0 LSS %DBug%  @echo SCRIPT:   CURPDIR Passed [%P1%] %TeeOUT%
if exist "%P1%\."  (
   set RETMSG=Unexpectedly found Profile folder [%P1%] exists
   set RET=0
) else (
   set RETMSG=As expected, did not find Profile folder [%P1%]
   set RET=1
)
if 1 LSS %DBug%  @echo SCRIPT:   CURPDIR of [%P1%] returning [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set RETMSG=%RETMSG%
goto :EOF

:DIRCHK
::REM Check passed Dir for file.  Called from 'CHECKS' and others.
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Profile dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
setlocal
set RET=0
if 1 LSS %DBug%  @echo SCRIPT:  DIRCHK received 1:[%1] 2:[%2] 3:[%3]; Required 4:[%4] %TeeOUT%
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

if 1 LSS %DBug%  @echo SCRIPT:   DIRCHK Interpreted parameters as 1:[%P1%] 2:[%P2%] 3:[%P3%]; Required 4:[%P4%] %TeeOUT%
set ERRMSG=DIRCHK Failed to find [%P1%%P2%\%P3%]; Required [%P4%]
set PSET=%P1%%P2%\%P3%
set RETMSG="required"
if 0 EQU %P4%  set RETMSG="not required"
if 0 LSS %DBug%  @echo SCRIPT:   DIRCHK checking for %RETMSG% existence of [%PSET%] %TeeOUT%
if exist "%PSET%"  (
  set RET=1
  set RETMSG=[%PSET%] %RETMSG% file exists
)
if 1 LSS %DBug%  @echo SCRIPT:   DIRCHK %RETMSG% check returned [%RET%] %TeeOUT%
if 0 EQU %RET%  if 0 EQU %P4%  set RET=2
if 0 LSS %DBug%  @echo SCRIPT:   DIRCHK Returning %RETMSG% status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%RETMSG%
goto :EOF

:MKPROF
::REM Present choice to create missing Profile folder.  Called from 'NULDIR'.
::REM 'Required' parameter determines if failure to create is fatal (0).
setlocal
set RET=0
if 1 LSS %DBug%  @echo SCRIPT:  MKPROF received 1:[%1] 2:[%2] 3:[%3]; Required 4:[%4] %TeeOUT%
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

::REM 'RET' is here used to store result of Choice selection.
set PSET=%P1%%P2%
if 1 LSS %DBug%  @echo SCRIPT:  MKPROF Passing [%P3%] in [%PSET%]; Required [%P4%] %TeeOUT%
set ERRMSG=MKPROF Failed to create Profile [%PSET%]; Required [%P4%]
choice /C:YN /M "SCRIPT: Create the [%PSET%] profile (y) or Abort (n)"
set RET=%ERRORLEVEL%
if 1 LSS %DBug%  @echo SCRIPT:  MKPROF entered choice (1=Yes, 2=No) [%RET%] %TeeOUT%

::REM now reset 'RET' from 'choice' to return subroutine status in proper range.
::REM Failed requirement to create Profile folder: Pre-emptively Aborting!
if 2 EQU %RET%  if 1 EQU %P4%  goto :ABORT

::REM Chose not to create Profile.  Not required; so normal failure return.
if 2 EQU %RET%  (
  set RET=0
  set ERRMSG=MKPROF Chose not to create Profile [%PSET%]; Required [%P4%]
  endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
  goto :EOF
)

::REM Reset 'RET' to signal Profile creation status
set RET=0
if 1 LSS %DBug%  @echo SCRIPT: Chose to create profile [%P1%%P2%] %TeeOUT%
if %DBug% EQU 0  mkdir %PSET%
if exist "%PSET%\."  set RET=1
if 0 LSS %DBug%  @echo SCRIPT:  MKPROF Returning status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF

:MOVES
::REM called from 'MOVPROF'
::REM Move current files to CurProf folder, then NextProf files as current ones.
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
setlocal
set RET=0
if 0 LSS %DBug%  @echo SCRIPT:  MOVES received 1:[%1] 2:[%2] 3:[%3] 4:[%4]; Required 5:[%5] %TeeOUT%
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

::REM Move current files (base path) to CurProf dir.
if 0 LSS %DBug%  @echo SCRIPT:  MV2PROF Moving current files (base path) to CurProf dir. %TeeOUT%
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
::REM See subroutine ":MV2PROF" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Source dir, 3: Check file, 4: Dest dir, 5: Check file required
set PSET="%Parm1%" "" "%Parm3%" "%Parm2%" %Parm5%
if 1 LSS %DBug%  @echo SCRIPT:  MV2PROF Passing [%PSET%] %TeeOUT%
call :MV2PROF %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
::REM ERRMSG returned from MV2PROF contains status
if 1 LSS %DBug%  @echo SCRIPT:  MV2PROF %ERRMSG% status [%RET%] %TeeOUT%
if 0 EQU %RET%  goto :ABORT


::REM Move from NextProf to current dir.
if 0 LSS %DBug%  @echo SCRIPT:  MV2PROF Moving files from NextProf to current dir. %TeeOUT%
::REM 1: base path, 2: CurProfile dir, 3: check file, 4: NextProfile dir, 5: Check file required (0=No,1=Yes)
::REM See subroutine ":MV2PROF" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Source dir, 3: Check file, 4: Dest dir, 5: Check file required
set PSET="%Parm1%" "%Parm4%" "%Parm3%" "" %Parm5%
if 1 LSS %DBug%  @echo SCRIPT:  MV2PROF Passing [%PSET%] %TeeOUT%
call :MV2PROF %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
::REM ERRMSG returned from MV2PROF contains status
if 1 LSS %DBug%  @echo SCRIPT:  MV2PROF %ERRMSG% status [%RET%] %TeeOUT%
if 0 EQU %RET%  goto :ABORT
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF

:MV2PROF
::REM Called from 'MOVES'
::REM  Move files from source to destination folder
setlocal
set RET=0
if 0 LSS %DBug%  @echo SCRIPT:  MV2PROF Move files from source to destination folder. %TeeOUT%
if 1 LSS %DBug%  @echo SCRIPT:  MV2PROF received 1:[%1] 2:[%2] 3:[%3]; 4:[%4]; Required 5:[%5] %TeeOUT%
::REM P1 = base path
set P1=%1
set P1=%P1:"=%
::REM P2 = Source dir
set P2=%2
set P2=%P2:\=%
set P2=%P2:"=%
if NOT %P2%~==~  set P2=\%P2%
::REM P3 = Check file
set P3=%3
set P3=%P3:"=%
::REM P4 = Destination dir
set P4=%4
set P4=%P4:\=%
set P4=%P4:"=%
if NOT %P4%~==~  set P4=\%P4%
::REM P5 = Check file required (0=No,1=Yes)
set P5=%5
set P5=%P5:"=%

:REM "mv" parameters: -f=Force overwrite; want files moved out regardless of date
set mvcmd=mv -f

::REM First DIRCHK that source dir file exists.
if 0 LSS %DBug%  @echo SCRIPT:   MV2PROF-DIRCHK that source dir file exists. %TeeOUT%
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: target dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
set PSET="%P1%" "%P2%" "%P3%" %P5%
if 1 LSS %DBug%  @echo SCRIPT:   MV2PROF-DIRCHK Passing [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
set ERRMSG=MV2PROF-DIRCHK Failed to find current [%PSET%]; Required [%P4%]
::REM Failure here is too fatal even for testing to continue.
if 0 EQU %RET%  goto :XMV2PROF

set PSET="%P1%%P2%\%P3%" "%P1%%P4%"
if 1 LSS %DBug%  @echo SCRIPT:   MV2PROF Passing [%mvcmd%] cmd [%PSET%] %TeeOUT%
set ERRMSG=Failed [%mvcmd%] cmd [%PSET%]
if 0 LSS %DBug% (
   @echo SCRIPT:   MV2PROF - command tobe [%mvcmd% %PSET%] %TeeOUT%
   @echo SCRIPT:   MV2PROF - DBug level [%DBug%] prevented actual execution. Check syntax for errors. %TeeOUT%
   set RET=1
   @echo SCRIPT:   MV2PROF - Faking move return [%RET%] %TeeOUT%
   set ERRMSG=Faking [%mvcmd%] cmd [%PSET%] success
) else (
   @echo SCRIPT:   MV2PROF - command is [%mvcmd% %PSET%] %TeeOUT%
   %mvcmd% %PSET% 2>&1 %TeeOUT%
   set RET=%ERRORLEVEL%
   @echo SCRIPT:   MV2PROF - mvcmd ERRORLEVEL [%RET%] %TeeOUT%
   set RET=0
::REM Verify move by check file P3 being present in destination folder P4.
   if exist "%P1%%P4%\%P3%"  (
      set RET=1
      set ERRMSG=MV2PROF - Check file [%P3%] exists in destination folder [%P2%]
   )
::REM Verify move by check file P3 being absent from source folder P2.
   if exist "%P1%%P2%\%P3%"  (
      set RET=0
      set ERRMSG=MV2PROF - Check file [%P3%] still exists in source folder [%P2%]
   )
)
if 0 EQU %RET%  (
   if 0 LSS %DBug% (
      @echo SCRIPT:   %ERRMSG%. %TeeOUT%
      @echo SCRIPT:   MV2PROF - Normally this error would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      @echo SCRIPT:  MOVES-MV2PROF - DBug level [%DBug%] prevented actual execution. Ignore any "file found" error. %TeeOUT%
      set RET=1
      @echo SCRIPT:  MOVES-MV2PROF - Faking move success, return [%RET%] %TeeOUT%
      set ERRMSG=[%mvcmd%] cmd [%PSET%] success faked
   ) else (
      goto :ABORT
   )
else (
   set ERRMSG=[%mvcmd%] cmd [%PSET%] success
)


:XMV2PROF
if 1 LSS %DBug%  @echo SCRIPT:   MV2PROF %ERRMSG%; status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF

:RENAMS
::REM called from 'MOVPROF' instead of 'move' subroutines.
::REM Rename Default folder to CurProf folder, then NextProf folder as Default.
::REM 1: base path, 2: Default dir, 3: CurProfile dir, 4: check file, 5: NextProfile dir
setlocal
set RET=0
if 0 LSS %DBug%  @echo SCRIPT:  RENAMS received 1:[%1] 2:[%2] 3:[%3] 4:[%4] 5:[%5] %TeeOUT%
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

::REM Rename current (default) folder to CurProf folder.
@echo SCRIPT:  RENAMS "%Parm2:~0,4%" Default folder to CurProf folder %TeeOUT%
::REM See subroutine ":RN2DIR" for parameter definitions. Enclose strings in double quotes.
::REM 1: Base path, 2: Src dir, 3: Check file, 4: Dest dir
set PSET="%Parm1%" "%Parm2%" "%Parm4%" "%Parm3%"
if 0 LSS %DBug%  @echo SCRIPT:  RENAMS-RN2DIR Passing [%PSET%] %TeeOUT%
call :RN2DIR %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
if 1 LSS %DBug%  @echo SCRIPT:  RENAMS-RN2DIR Returning [%PSET%] status [%RET%] %TeeOUT%
set ERRMSG=RENAMS-RN2DIR Failed [ren] cmd [%PSET%]
if 0 EQU %RET%  (
   if 0 LSS %DBug% (
      @echo SCRIPT:    %ERRMSG%. %TeeOUT%
      @echo SCRIPT:    RENAMS-RN2DIR Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      @echo SCRIPT:    RENAMS-RN2DIR - DBug level [%DBug%] prevented actual execution. Ignore any "failed" or "file found" error. %TeeOUT%
      set RET=1
      @echo SCRIPT:    RENAMS-RN2DIR - Faking rename return [%RET%] %TeeOUT%
      set ERRMSG=Faking rename of "%Parm2:~0,4%" Default folder to CurProf folder success
   ) else (
      goto :ABORT
   )
) else (
  set ERRMSG=rename of "%Parm2:~0,4%" Default folder to CurProf folder success
)
if 0 LSS %DBug%  @echo SCRIPT:  RENAMS %ERRMSG%; status [%RET%] %TeeOUT%
@echo . %TeeOUT%

::REM Rename from NextProf dir to current (default) dir.
@echo SCRIPT:  RENAMS "%Parm2:~0,4%" NextProf folder to Default folder %TeeOUT%
::REM See subroutine ":RN2DIR" for parameter definitions. Enclose strings in double quotes.
::REM 1: Base path, 2: Source (Next Prof) dir, 3: Check file, 4: Dest (Default) dir
set PSET="%Parm1%" "%Parm5%" "%Parm4%" "%Parm2%"
if 0 LSS %DBug%  @echo SCRIPT:  RENAMS-RN2DIR Passing [%PSET%] %TeeOUT%
call :RN2DIR %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
if 1 LSS %DBug%  @echo SCRIPT:  RENAMS-RN2DIR Returning [%PSET%] status [%RET%] %TeeOUT%
set ERRMSG=RENAMS-RN2DIR Failed [ren] cmd [%PSET%]
if 0 EQU %RET%  (
   if 0 LSS %DBug% (
      @echo SCRIPT:    %ERRMSG%. %TeeOUT%
      @echo SCRIPT:    RENAMS-RN2DIR Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      @echo SCRIPT:    RENAMS-RN2DIR - DBug level [%DBug%] prevented actual execution. Ignore any "failed" or "file found" error. %TeeOUT%
      set RET=1
      @echo SCRIPT:    RENAMS-RN2DIR - Faking rename return [%RET%] %TeeOUT%
      set ERRMSG=Faking rename of "%Parm2:~0,4%" NextProf folder to Default folder success
   ) else (
      goto :ABORT
   )
) else (
  set ERRMSG=rename of "%Parm2:~0,4%" NextProf folder to Default folder success
)

:XRENAMS
if 1 LSS %DBug%  @echo SCRIPT:  RENAMS %ERRMSG%; status [%RET%] %TeeOUT%
@echo . %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF

:RN2DIR
::REM Called from 'RENAMS'
::REM Rename source folder to destination folder.
::REM 1: base path, 2: Src dir, 3: Check file, 4: Dest dir
setlocal
set RET=0
if 0 LSS %DBug%  @echo SCRIPT:  RN2DIR Rename source folder to destination folder. %TeeOUT%
if 1 LSS %DBug%  @echo SCRIPT:  RN2DIR received 1:[%1] 2:[%2] 3:[%3] 4:[%4] %TeeOUT%
::REM P1 = base path
set P1=%1
set P1=%P1:"=%
::REM P2 = Source dir
set P2=%2
set P2=%P2:\=%
set P2=%P2:"=%
::REM if NOT %P2%~==~  set P2=\%P2%
::REM P3 = check file
set P3=%3
set P3=%P3:"=%
::REM P4 = Dest dir
set P4=%4
set P4=%P4:\=%
set P4=%P4:"=%
::REM Parm5 = Check file required (0=No,1=Yes)
set Parm5=%5
set Parm5=%Parm5:"=%

set rncmd=ren

if 0 LSS %DBug%  @echo SCRIPT:   RN2DIR Received 1:[%P1%] 2:[%P2%] 3:[%P3%] 4:[%P4%] %TeeOUT%
::REM First DIRCHK that file in Source (default) dir exists.
if 0 LSS %DBug%  @echo SCRIPT:   RN2DIR-DIRCHK that source dir file exists. %TeeOUT%
::REM See subroutine ":DIRCHK" for parameter definitions. Enclose strings in double quotes.
::REM 1: base path, 2: Source dir, 3: Check file, 4: Required
::REM 'Required' parameter determines if missing file is fatal (0).
set PSET="%P1%" "%P2%" "%P3%" 1
if 1 LSS %DBug%  @echo SCRIPT:   RN2DIR-DIRCHK Passing current [%PSET%] %TeeOUT%
call :DIRCHK %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
@echo SCRIPT:   DIRCHK %ERRMSG%; status [%RET%] %TeeOUT%
set ERRMSG=RN2DIR-DIRCHK Failed to find current [%PSET%]; Required [1]
::REM Failure here is too fatal even for testing to continue.
if 0 EQU %RET%  goto :XRN2DIR

if 1 LSS %DBug%  @echo SCRIPT:   RN2DIR-DIRCHK found required current [%P1%\%P2%\%P3%]. Proceeding ... %TeeOUT%
::REM Next CURPDIR that Dest dir does not exist.
if 0 LSS %DBug%  @echo SCRIPT:   RN2DIR-CURPDIR that Dest folder does not exist. %TeeOUT%
::REM See subroutine ":CURPDIR" for parameter definitions. Enclose strings in double quotes.
::REM 1: profile folder path to be tested
::REM 'Required' parameter determines if missing file is fatal (0).
set PSET="%P1%\%P4%"
if 1 LSS %DBug%  @echo SCRIPT:   RN2DIR-CURPDIR Passing [%PSET%] %TeeOUT%
call :CURPDIR %PSET%
::REM Trim off any unexpected trailing characters from RET; should be single digit
set RET=%RET:~0,1%
::REM In this instance: if folder exists, test has failed and RET=0.
::REM 0= dir present, which is fatal for renaming.
set ERRMSG=-CURPDIR Unexpected existing dest dir [%PSET%]; status [%RET%]
::REM Failure here is too fatal even for testing to continue.
if 0 EQU %RET%  goto :XRN2DIR

if 1 LSS %DBug%  @echo SCRIPT:   RN2DIR-CURPDIR As expected, did not find existing dest dir [%PSET%]. Proceeding ... %TeeOUT%
set PSET="%P1%\%P2%" "%P4%"
if 0 LSS %DBug%  @echo SCRIPT:   RN2DIR renaming Source dir to Dest dir. %TeeOUT%
if 1 LSS %DBug%  @echo SCRIPT:   RN2DIR - [%rncmd%] cmd [%PSET%] %TeeOUT%
::REM Verify rename by check file P3 being present in destination folder P4.
::REM Destination dir should not exist unless rename was a success.
::REM Verify full rename by source folder not existing.
::REM If source dir still exists, rename failed somehow.
if 0 LSS %DBug%  (
   @echo SCRIPT:   RN2DIR - command tobe [%rncmd% %PSET%] %TeeOUT%
   @echo SCRIPT:   RN2DIR - DBug level [%DBug%] prevented actual execution. Ignore any "file found" error. %TeeOUT%
   @echo SCRIPT:   RN2DIR - Faking rncmd return [%RET%] %TeeOUT%
   set ERRMSG=Faking [%rncmd%] cmd [%PSET%] success
) else (
   @echo SCRIPT:   RN2DIR - command is [%rncmd% %PSET%] %TeeOUT%
   %rncmd% %PSET% %TeeOUT% 2>&1
   set RET=0
   @echo SCRIPT:   RN2DIR Verifying Dest folder [%P1%\%P4%\%P3%] check file. %TeeOUT%
   if exist "%P1%\%P4%\%P3%"  (
     @echo SCRIPT:   RN2DIR Verifying Source dir does not still exist. %TeeOUT%
     if exist "%P1%\%P2%\."  (
        set ERRMSG=Failed renaming - Source folder [%P1%\%P2%\.] still exists
        set RETMSG=Failed renaming - Source folder still exists
     ) else (
        set RET=1
        set ERRMSG=Rename success - Source [%P1%\%P2%\.] missing; Dest [%P1%\%P4%\%P3%] exists
        set RETMSG=Rename success - Source folder missing; Dest folder exists.
     )
   ) else (
     set ERRMSG=Failed renaming - Dest folder [%P1%\%P4%\%P3%] doesn't exist
     set RETMSG=Failed renaming - Dest folder doesn't exist
   )
)
if 0 LSS %DBug%  @echo SCRIPT:   RN2DIR %ERRMSG%. %TeeOUT%
if 0 EQU %DBug%  @echo SCRIPT:   RN2DIR %RETMSG%. %TeeOUT%

if 0 EQU %RET%  (
   if 0 LSS %DBug% (
      @echo SCRIPT:    RN2DIR-CURPDIR Normally this would cause an ABORT.  Test Proceeding as if no error ... %TeeOUT%
      @echo SCRIPT:    MOVES-RN2DIR - DBug level [%DBug%] prevented actual execution. Ignore any dir related error. %TeeOUT%
      set RET=1
      @echo SCRIPT:    MOVES-RN2DIR - Faking rncmd success, return [%RET%] %TeeOUT%
      set ERRMSG=Faking [%rncmd%] cmd [%PSET%] success
   ) else (
      goto :ABORT
   )
)

:XRN2DIR
@echo SCRIPT:   RN2DIR %ERRMSG%; status [%RET%] %TeeOUT%
endlocal & set RET=%RET% & set ERRMSG=%ERRMSG%
goto :EOF

:HELP
@echo SCRIPT: %ERRMSG%. %TeeOUT%
@echo SCRIPT: Desired Profile cannot be current one [%CurProf%]. %TeeOUT%
@echo SCRIPT: Choose the Game Profile to become the new 'current game'. %TeeOUT%
@echo SCRIPT: Recognizes only one of the following valid parameters: %TeeOUT%
set X=0
for %%z in (%ProfileList%) do CALL :PARMLST %%z
choice /C:1230 /M "SCRIPT: Enter nr of desired Game Profile (1-%X%) or 0=Exit"
goto :PARM_%ERRORLEVEL%

:PARMLST
set /a X+=1
@echo SCRIPT: %X%: %1 %TeeOUT%
goto :EOF

:PARM_1
set NextProf=Game
goto :PARMCHK

:PARM_2
set NextProf=MultiMerge
goto :PARMCHK

:PARM_3
set NextProf=Test
goto :PARMCHK

:PARM_255
@echo SCRIPT: Invalid 'choice' argument/option. %TeeOUT%
goto :DONE

:PARM_0
goto :DONE

:ABORT
@echo SCRIPT: %ERRMSG%. %TeeOUT%
@echo SCRIPT: Files may be out of sync.  Aborting! %TeeOUT%

:DONE
@echo SCRIPT: Terminated at [%Date% %Time%]. %TeeOUT%
pause
popd
endlocal
exit
