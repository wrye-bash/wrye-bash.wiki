> **NOTE:** Before posting an issue, **be sure to ask at the official thread** (links
in the readme [front page readme](https://github.com/wrye-bash/wrye-bash)), maybe the
> bug is already fixed in some development version or you are doing something wrong.
> Post an issue on github **ONLY** after doing so and making sure the bug is not already
> on the bug tracker.

Try to give us enough information to diagnose your problem.
The following information is useful to us:

* **Your operating system!** If on windows and UAC is enabled and the game is in the default directory
(ex C:\Program Files (x86)\Bethesda Softworks\Oblivion) _please_ install it somewhere else.
This can cause lots of problems.

* **Wrye Bash version!** _Also_ specify if you are using Python Wrye Bash, or Standalone Wrye Bash exe ( WBSA ).
If you're using a development version, be sure to include the commit SHA.

* **Bug description** - be sure to include:
 - what you did (_step-by-step_),
 - what you expected, and 
 - what happened.

* Any and every **error message** you encounter: please produce the **BashBugDump.log** (see the section [below](https://github.com/wrye-bash/wrye-bash/wiki/%5Bgithub%5D-Reporting-a-bug)). Failing to do so will hinder debugging - post
at least the contents of any `stdout/stderr` window that pops up with errors (python tracebacks).

* Are you using a **bash.ini** ? If so, include its contents (in spoiler tags, please!).

* Is the problem related to the **Bashed Patch** ? If so include the following:
  * Your Load Order (in spoiler tags). Right click on a column header in the Mods tab > 'List Mods...'.
  * Your Bashed Tags (in spoiler tags). Right click on a column header in the Mods tab > 'List Bash Tags...'.
  * Your Bashed Patch config (in spoiler tags). Right click on the Bashed patch in the Mods tab > 'List Patch Config...'.

 To increase your chances your BP bug is fixed (to a number greater than 0) be sure to supply **the minimal load order**
**and patch options that reproduce your bug**. That is, unselect all batch patch options and deactivate all the mods then
try to pin down which options and which mods trigger the bug.

* If you think you've found an error using Standalone Wrye Bash, be sure to uninstall ALL python components and test it again first,
to be sure we get an accurate report. Having python installed can sometimes trick the Standalone Wrye Bash into thinking that it has
all of the files it requires, even if it really doesn't.

## **The bashbugdump.log**

The `bashbugdump.log` contains precious information on your python install, encodings etc -
_you must add this to your report._ To generate it:


######Python version

Launch `Wrye Bash Debug.bat` (recommended)  or fire up a command prompt, navigate to Mopy and issue:

    C:\path\to\Mopy>c:\path\to\Python27\python.exe "Wrye Bash Launcher.pyw" -d

 `C:\path\to\Mopy>"Wrye Bash Launcher.pyw" -d` won't work.


######Standalone version

Fire up a command prompt, which will look similar to this:

    C:\Users\Username>

ensure you know the full path to your Wrye Bash installation, and type ( changing path\to\mopy accordingly ) :

    chdir /D "C:\path\to\Mopy"

Your command prompt should now read ..

    C:\path\to\Mopy>

Now type:

    "Wrye Bash.exe" -d

Wrye Bash should now launch, and doing it this way the output of errors will be redirected to Mopy/bashbugdump.log and no more stdout/stderr windows will pop up.

The bashbugdump.log is a text file ( loads into Windows Notepad ), and the contents can be pasted into forum posts.

<br/>

#####Bash log files:

Apart from the bashbugdump.log Bash may create a couple other log files in the Mopy directory:

- `bashbugdump_startup.log` - if using  `Wrye Bash Debug.bat` all info before we redirect it to the bashbugdump.log
ends up here - and it is usually not very important (has a stray loot (?) print also:
`[2015-10-04 15:20:30.941645] [0x80000126] [trace]   Getting path to %LOCALAPPDATA%.`)
- `bash.log` - some logging info from BAIN, you may ignore this too
- If something goes wrong with the Standalone Wrye Bash before we redirect to bashbugdump.log you may see a message from windows
reading:

 ```
Errors occurred

See the logfile 'C:\path\to\Mopy\Wrye Bash.exe.log' for details
```
 and a `Wrye Bash.exe.log` will be created. Post it if there.
