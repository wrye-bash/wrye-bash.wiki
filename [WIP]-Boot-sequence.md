## Blockers & Related Issues
* Configuring paths via settings ([#572](https://github.com/wrye-bash/wrye-bash/issues/572)), see profiles below
* Tests ([#508](https://github.com/wrye-bash/wrye-bash/issues/508)) - any specification we come up with should be tested for regressions
* Python 3 ([#460](https://github.com/wrye-bash/wrye-bash/issues/460)) for sure, no way are we proceeding with complicated stuff like this on py2
* Profiles ([#250](https://github.com/wrye-bash/wrye-bash/issues/250)) - any specification for the boot procedure should take profiles into account
* Settings refactoring ([#178](https://github.com/wrye-bash/wrye-bash/issues/178)) is part of this
* Persistent language setting ([#26](https://github.com/wrye-bash/wrye-bash/issues/26)) should be addressed here

## Open Problems & TODOs
* We need a headless mode - ref [#568](https://github.com/wrye-bash/wrye-bash/issues/568), [#554](https://github.com/wrye-bash/wrye-bash/issues/554), [#508](https://github.com/wrye-bash/wrye-bash/issues/508), etc.
* Keep non-Bethesda games in mind! The long-term goal of (most of) our refactoring is to get Wrye Bash to handle *all* games.

## Main Goals
* We need a reliable way to show the users intelligible errors, so if any issues pop up either:
    * The user can fix it if it's a configuration/installation error.
    * Dev's can fix it if it's a code bug.
* We need to read in user's configuration options:
    * Command line options
    * INI settings
    * Some early boot data file (at least for language - or store in the INI?)
    * Settings stored in BashSettings.dat
* We want to get to a "working" GUI state without any code issues causing problems getting there.
* This is also related to *where* user settings are stored (but not how those settings are logically presented in the code).

## Thoughts on settings:
* Extremely early user settings that are needed even before we know there are no bugs in the code should be provided via the command line.
* Settings specified via command line should override those in the INI (extremely useful for testing something, e.g. launching with a bunch of different languages quickly).
* Early settings via INI:
    * The INI should be used for persistent settings, so probably want to logically divide it into two sections:
        * Early boot settings (which game, which language, etc)
        * Other persistent settings:  We need to balance two things here.  INI settings are easy to set and forget, **as well as** to quickly setup a new install to your desired preferences.  However, moving more persistent settings to pickled settings would clean up the INI and move most of the persistent settings to a centralized location.
* All other settings via (many?) pickled settings file(s?).  Might be a good idea to segregate settings into multiple pickle files.  For example:
    * One pickle for BAIN data
    * One pickle for plugin data cache
    * One pickle for saves data cache
    * One pickle for UI options (colors, statusbar icons)
    * One pickle for UI state (window positions, which tab has focus, sort options for columns, etc)
    * One pickle for each bashed patch config (this is already the case)
    * More?
* UI options and UI sate might be better in one pickle file, not sure.  Segregating allows us to wipe out only some of the settings if errors occur, rather than all settings.

## Some thoughts on things we need to do to accomplish this, and a rough order they could happen:
One Python 2, we have to establish the unicode import hook absolutely first, otherwise importing any module could fail.
1. Parse command line arguments: Needed for next step, but because of this, we need this to never fail, so invalid arguments etc allowed, defer reporting of errors until after the next step.  Specifically we need to check for debug level (other options will be handled later).
2. Establish reliable error reporting:  This definitely needs to happen first (except for the exception above).
    * Setup a dummy translation function (to be replaced later by the actual translation function)
    * Establish error reporting via stdin/stderr (and redirect to log file if specified in the command line (debug mode switch).  We might want an exceptionhook here to also feed more information into the tracebacks of unhandled exceptions.
    * Establish error reporting via tk
    * Establish error reporting via wx:
        * Should load resources (icons), with graceful fallback if failure occurs
    * At any stage, use the highest level error reporting service established to report errors.  This could be accomplished for example by providing a `show_error` method that is dynamically changed as each reporting method is established.
    * We should seriously consider using the logging module as well.  This will make it much easier to print debug info/warnings/etc easily.  Ie, a more fine-grained version of deprint, with easier configuration of where the messages go.
    * All of the steps must be guaranteed to never fail with an exception (ie: if wx is not present, we still proceed, but error reporting is via tk)
3. Set up any platform specific early setup required:
    * High-DPI awareness
    * Windows taskbar icon
4. Parse early user settings:
    * Provided via command line (and/or INI?): Language, desired game, launch as admin, etc
5. Setup localization/internationalization:
    * Complicated interplay between python and wx unfortunately
    * Sets up the translation function (`_`)
6. Verify Dependencies:
    * Standalone: not required, dependencies are packaged (except for python-lz4, which fails if the MSVC 2010 x64 redist is missing)
    * Python version: check all required modules are present
    * This *should* be the first point that the user sees an error message that can halt startup.
7. Perform the single instance check.  As an added goody we could have this bring the current bash instance to the foreground.
    * We will want to move this until after the game is chosen -> allow multiple WB's, one per game
    * And remember profiles - no two WB instances for the same game, even if different profiles are used
8. Load UI related saved settings:  If any fail we need to gracefully fall back to defaults.
    * UI settings
    * UI state
    * Here might be a good place to ask about restoring/backing up settings?
9. Setup the GUI in working order:
    * With a properly decoupled UI, we can show the full Wrye Bash UI even if there are issues with detecting the game or loading settings.  This one's probably a long way off.
    * This would also allow us to change what game is being managed without relaunching.
    * Our goal should be that this state is always reachable unless there are bugs in the UI code, which will be reported via our error reporting and exiting.
10. Select a game to manage:
    * Either specified by the user (command line or INI)
    * Or detected automatically
    * This would be the first time any game/*.py file should be loaded.
    * We should also provide more information about why game detection fails: currently we just don't show it and say it wasn't detected (unless you read deprint outputs: then you might see a traceback), but we should split this into at least two reasons: not detected but the code is in working order, or errors in the game specific code means bash cannot manage it even if present.
    * Keep profiles in mind here: in the future we want to show a profile selection GUI instead of a game selection GUI!
11. Read game specific data:
    * Read plugin data cache
    * Read BAIN data cache
    * Read saves data cache
    * Read load order
    * Update UI components with updated data
    * By waiting until the UI is in working order, we can show any errors and allow the user to correct them without restarting bash (Many times when tinkering with python 3, I had load order reading issues that could only be corrected by fixing up the code as well as deleting my settings pickle).  To allow users to correct these issues, we probably want a way for users to manually reload any of the above game specific settings, or wipe them out completely to be reconstructed.

An important goal here to ensure 1 and 2 happen reliably is to separate these out into modules that can be loaded without touching any other modules of bash, or where they do touch them they are wrapped in try/excepts.
The code in this module needs to be heavily scrutinized for errors (read tests!).
Ideally we'll have tests for everything, but this one would have highest priority for writings tests first.