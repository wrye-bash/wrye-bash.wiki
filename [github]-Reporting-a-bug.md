Try to give us enough information to diagnose your problem.
The following information is useful to us:

* What version of Wrye Bash are you using? If you're using a development version, be sure to include the commit SHA.
Are you using Python Wrye Bash, or Wrye Bash Stand Alone exe ( WBSA ) ?

* What are all the symptoms? Be sure to include what you did (step-by-step is helpful),
what you expected, and what happened.

* What do you see? Error messages are very valuable to us.

* What version of Windows are you using? Is UAC enabled and is the game in the default directory
(ex C:\Program Files (x86)\Bethesda Softworks\Oblivion) ? If it is, please install it somewhere else.
This can cause lots of problems.

* Are you using a bash.ini? If so, include its contents (in spoiler tags, please!).

* Is the problem related to the Bashed Patch? If so include the following:
  * Your Load Order (in spoiler tags). Get this by right clicking on a column header in the Mods tab, and selecting 'List Mods...'.
  * Your Bashed Tags (in spoiler tags). Get this by right clicking on a column header in the Mods tab, and selecting 'List Bash Tags...'.
  * Your Bashed Patch config (in spoiler tags). Get this by right clicking on the Bashed Patch and selecting 'List Patch Config...'.

* If you're using WBSA, things are a bit trickier. There are currently a few known issues:
  1. Wrye Bash wont work correctly if you launch it from the command line (DOS). Always launch by double clicking the exe or a shortcut to it.
  2. Due to issue #1, no debug mode is available. Some errors that happen will still be printed either to a "Wrye Bash.exe.txt" file, or to the "stdout/stderr" window that shows up with errors sometimes.

* If you think you've found an error using WBSA, be sure to uninstall ALL python components and test it again first,
to be sure we get an accurate report. Having python installed can sometimes trick the WBSA into thinking that it has
all of the files it requires, even if it really doesn't.