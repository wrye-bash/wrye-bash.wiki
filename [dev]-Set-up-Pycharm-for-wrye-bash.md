**NB: Most of the instructions are probably obsolete by now. The scopes were
really useful when CBash still existed, but that's gone now - as is a lot of
other cruft.**

Pycharm is the _recommended_ way of developing Wrye Bash. This way we
can have common code formatting, warnings, run/debug configurations
etc - plus Wrye Bash being a rather big project really needs the
support an IDE can offer (as in _you introduce bugs_ if not using an IDE).

#### tl;dr

1. Clone this repository
2. Clone https://github.com/Utumno/wrye-bash-pycharm
3. Drop the `.idea` folder from repository in step 2 to the wrye-bash clone from step 1
4. In Pycharm go to File > Open and navigate to the clone from step 1.


##### Dissecting pycharm settings

If you are already using pycharm for Wrye Bash you might want to merge your settings. This is _not_ needed
if you are _just_ using Pycharm - the settings in repo in step two are not the "global" Pycharm settings,
so it won't mess up with your install.

To merge your settings fire up your directory diff tool of preference (I use Beyond Compare) and compare your
`.idea/` folder to the one from step 2.

![broken-dialogs](images/pycharm_bc_settings.jpg)

- runConfigurations, scopes:
Not strictly needed - just give you an idea of what I am looking at - a useful scope is `wrye_bash_all_no_cint`
(excludes also bish, chardet, docs etc).
- inspectionProfiles:
I use `default_copy_no_typos` which means the warnings I see and care about are those included in this one.
It's basically very close to the default but I do recommend you copy that over and set it as project default.
- **codeStyleSettings.xml**:
this is the single most needed file you need to copy over - that is the formatting rules used for the code.
You still have to hand edit wraps manually as seen in the code.
- workspace.xml:
is not versioned - you won't see it in the compare. This is your local settings (such as your local
run configurations, opened files and their display state etc) - you keep those of course.
- dictionaries:
copy this over - a (crude but correct) script for merging pycharm dictionaries is here:
https://github.com/Utumno/wrye-bash-pycharm/blob/26c3f68e52d522ec66a079f36003d6b5496a9fc5/merge%20dicts.py. Bash has a lot of stuff (like record names,
game names etc) marked as typos, I hand added a bunch of those to those dictionaries - still not an accident
I use a 'no_typos' inspection.
- misc.xml:
project interpreter name - 2.7.10 currently. Use this as the project interpreter,
will show as invalid - edit it to point to a valid path to a python 2.7.10 install.

It's a good idea to backup your Pycharm settings too - used to be done with
[IntelliJ Configuration Server Plugin](https://plugins.jetbrains.com/plugin/4560)
but this is deprecated in favor of
[Settings Repository](https://plugins.jetbrains.com/plugin/7566?pr=webStorm).
End result is a repository with your IDE settings - mine is at
https://github.com/Utumno/pycharm-settings.

