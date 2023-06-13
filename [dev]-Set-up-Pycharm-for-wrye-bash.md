## Intro
Pycharm is the _recommended_ way of developing Wrye Bash. This way we
can have common code formatting, warnings, run/debug configurations
etc - plus Wrye Bash being a rather big project really needs the
support an IDE can offer (as in _you introduce bugs_ if not using an IDE).

## Setup
1. Right click in a folder where you want to place the WB folder and
   click 'Git Bash Here'.

1. If you have permissions for the main repo, clone it:

   ```
   git clone https://github.com/wrye-bash/wrye-bash.git
   ```

1. Otherwise, [fork the repo](https://github.com/wrye-bash/wrye-bash/fork) and clone your fork:

   ```
   git clone https://github.com/YOUR_USERNAME_HERE/wrye-bash.git
   ```

1. You should now have a `wrye-bash` folder containing your
   local copy of the repo. Do *not* launch PyCharm yet! If
   you already have, delete the `.idea` folder it created
   inside your `wrye-bash` folder.

1. [Download our shared `.idea` folder](https://github.com/wrye-bash/pycharm-settings/archive/refs/heads/dev.zip)
   and place it in your `wrye-bash` folder. You can also try cloning [the repo](https://github.com/wrye-bash/pycharm-settings),
   but I found that that breaks once you build WB. (TODO: maybe just include it as a submodule?)

1. Now you can launch PyCharm. You should have the correct inspection
   settings, code style, launch configurations, etc.

## Tips
It's a good idea to backup your Pycharm settings too - used to be done with
[IntelliJ Configuration Server Plugin](https://plugins.jetbrains.com/plugin/4560)
but this is deprecated in favor of
[Settings Repository](https://plugins.jetbrains.com/plugin/7566?pr=webStorm).
End result is a repository with your IDE settings - mine is at
https://github.com/Utumno/pycharm-settings.

