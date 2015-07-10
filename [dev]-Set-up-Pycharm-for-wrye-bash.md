DRAFT!

Pycharm is the _recommended_ way of developing Wrye Bash. This way we can have common code formatting, warnings, run/debug configurations etc - plus Wrye Bash being a rather big project really needs the support an IDE can offer (as in _you introduce bugs_ if not using an IDE). To get you up and running:

1. Clone this repository
2. Clone https://github.com/Utumno/wrye-bash-pycharm
3. Drop the `.idea` folder from repository in step 2 to the wrye-bash clone from step 1
4. In Pycharm go to File > Open and navigate to the clone from step 1.

It's a good idea to backup your Pycharm settings too - used to be done with [IntelliJ Configuration Server Plugin](https://plugins.jetbrains.com/plugin/4560) but this is deprecated in favor of [Settings Repository](https://plugins.jetbrains.com/plugin/7566?pr=webStorm). End result is a repository with your IDE settings - mine is at https://github.com/Utumno/pycharm-settings.

The inspection I use is `default_copy_no_typos` and a useful scope is `wrye_bash_all_no_cint` (excludes also bish, chardet, docs etc).
