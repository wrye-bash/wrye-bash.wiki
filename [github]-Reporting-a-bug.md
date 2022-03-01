**IMPORTANT**: Before posting an issue, be sure to ask at the official thread (linked
under [Questions & Feedback](https://github.com/wrye-bash/wrye-bash#questions--feedback-)
on our front page readme); maybe the bug is already fixed in some development version
or you are doing something wrong. Post an issue on github **ONLY** after doing so
and then making sure the bug is not already on the bug tracker by searching on
the key elements of your problem.
See the GitHub [Searching issues](https://help.github.com/articles/searching-issues/)
article for more ideas.

### Posting issues guidelines

When asking for help (initially at the official forums thread linked to above)
please provide all of the following info:

* **Bug description** - be sure to include:
  * what you did (_step-by-step_),
  * what you expected, and
  * what happened.

* Any and every **error message** you encounter: please produce the
**BashBugDump.log** (see the section [below](#the-bashbugdumplog)). Failing to do so
will hinder debugging - post at least the contents of any `stdout/stderr` window
that pops up with errors (python tracebacks).

* Are you using a **bash.ini** ? If so, include its contents (in spoiler tags, please!).

* Is the problem related to the **Bashed Patch** ? If so include the following (while on the Mods tab):
  * Your Load Order (in spoiler tags). 'View' > 'List Mods...'.
  * Your Bashed Tags (in spoiler tags). 'View' > 'List Bash Tags...'.
  * Your Bashed Patch config (in spoiler tags). Right click on the Bashed Patch > 'List Patch Config...'.

 To increase your chances your BP bug is fixed (to a number greater than 0) be
 sure to supply the **minimal load order and patch options that reproduce your
 bug.** That is, deselect all batch patch options and deactivate all the mods
 then try to pin down which options and which mods trigger the bug.

The rest of the info we need is also contained in **`bashbugdump.log`**. In
particular we need to know:

* **Your operating system!** If on Windows Vista or later and the game is in
the default directory (ex: *C:\Program Files (x86)\Bethesda Softworks\Oblivion*),
please install it somewhere else (like *C:\Games\Oblivion*). This can cause
lots of problems, due to UAC (User Account Control).

* **Wrye Bash version!** _Also_ specify if you are using Python Wrye Bash, or
Standalone Wrye Bash exe ( WBSA ). If you're using a development version, be
sure to include the *commit SHA*.

## **The bashbugdump.log**

The `BashBugDump.log` contains precious information on your python install, encodings etc -
_you must add this to your report._

#### Standalone version

In current Standalone versions, the log will be created on every run (overwriting the
previous one). Skip to the **`Retrieving the log file`** section.

----

If using python or the shortcuts from the installer you must generate this file - to do so:

##### Installer version

The installer creates shortcuts in your Start menu. They're named like the usual shortcuts, but with a ` (Debug Log)` appended.
Simply click the one for the game you're managing (e.g. for Skyrim, launch `Wrye Bash - Skyrim (Debug Log)`).

Then, scroll down to the `Retrieving the log file` section.

<!--
Fire up a command prompt, which will look similar to this:

    C:\Users\Username>

Ensure you know the full path to your Wrye Bash installation, and type
(changing `C:\path\to\mopy` accordingly):

    chdir /D "C:\path\to\Mopy"

Your command prompt should now read the equivalent of ..

    C:\path\to\Mopy>

Now type:

    "Wrye Bash.exe" -d

Then, scroll down to the `Retrieving the log file` section.

-->

##### Python version

Launch `Wrye Bash Debug.bat` (recommended)  or fire up a command prompt, navigate to Mopy and issue:

    C:\path\to\Mopy>c:\path\to\Python27\python.exe "Wrye Bash Launcher.pyw" -d

NB: `C:\path\to\Mopy>"Wrye Bash Launcher.pyw" -d` alone won't work. You need to
include the full path to the python executable.

Then, scroll down to the `Retrieving the log file` section.

### Retrieving the log file

Wrye Bash should now launch, and doing it this way the output of errors will be
redirected to `Mopy/bashbugdump.log` and no more stdout/stderr windows will pop up.
Reproduce whatever you did that caused the error so that it will get logged into
this file.  Note that you will have to close Wrye Bash afterward for the log file
to be complete.

The **bashbugdump.log** is a text file (loads into Windows Notepad), and the
contents can be pasted into forum posts.  (Please use "spoiler tags".)

If you used the installer shortcuts, **bashbugdump.log** will be in the game's Mopy folder.
Otherwise, it will be in the Mopy folder from which you launched Wrye Bash.

### Bash Log Files

Apart from the `bashbugdump.log` Bash may create a couple of other log files in the Mopy
directory:

* `bashbugdump_startup.log` - if using `Wrye Bash Debug.bat` all info before we
redirect it to the bashbugdump.log ends up here - and it is usually not very
important.
* If something goes wrong with the Standalone Wrye Bash before we redirect to
`bashbugdump.log` you may see a message from windows reading:

```
Errors occurred

See the logfile 'C:\path\to\Mopy\Wrye Bash.exe.log' for details
```
 and a `Wrye Bash.exe.log` will be created. Post it if there.
