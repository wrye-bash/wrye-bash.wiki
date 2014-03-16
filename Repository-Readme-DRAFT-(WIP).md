This is a wip Readme.md describing the repo - when done commit to the repo root (by .git/) and delete this page !

Wrye Bash
=========

Linky to pic will need updated when wrinkly get that stuff moved...

![wryebashscreenie](https://github.com/wrye-bash/wrye-bash.github.io/tree/master/docs/images/readme/wryeBash_Screenshot.png)

###About

This is a fork of the Wrye Bash related code from http://sourceforge.net/p/oblivionworks/code/HEAD/tree/. The `dev` branch forks at the SVN 3177 trunk revision.

###Requirements
* Python 2.7 or Python 3.3+(if working on PY3 Port)

  http://www.python.org/

* wxPython Classic 3.0(Preview Build fixes compiled issues on MSWindows until main wxPython page gets updated)
  
  http://wxpython.kosoftworks.com/preview/20140104/

* wxPython Project Phoenix(works with Python3) if developing for the phoenix refactoring.

  http://wxpython.org/Phoenix/snapshot-builds/

* pywin32 latest build for your Python

  https://sourceforge.net/projects/pywin32/files/pywin32/

* comtypes latest build for your Python

  https://sourceforge.net/projects/comtypes/files/comtypes/

###Installation

1. Install one of the supported games. Oblivion, Skyrim. (or Morrowind, Fallout3, Fallout:NewVegas, etc... if working on the integration ports)
2. Install Python and wxPython
3. Drop mopy wherever it should go depending on your setup.
4. Download the docs from https://github.com/wrye-bash/wrye-bash.github.io and drop them into mopy dir
5. TODO: Umm add links to the M$ redist stuff links here. Maybe fix order of operations...

dev-bash to your little hearts content.

###Contributing
Please read at least:

<ul>
    <li> <strong><a href="/wrye-bash/wrye-bash/wiki/%5Bgithub%5D-Branching-Model-&amp;-Using-The-Repository">[github] Branching Model &amp; Using The Repository</a></strong>
    </li>
    <li>
      <strong><a href="/wrye-bash/wrye-bash/wiki/%5Bgithub%5D-Contributing:-branching-and-merging-to-dev-using-rebase">[github] Contributing: branching and merging to dev using rebase</a></strong>
    </li>
    <li>
      <strong><a href="/wrye-bash/wrye-bash/wiki/%5Bdev%5D-Coding-Style">[dev] Coding Style</a></strong>
    </li>
  </ul>

###Main Branches

- [`dev`](https://github.com/wrye-bash/wrye-bash/tree/dev): the main development branch - approved commits end up here. _Do not directly push to this branch_ - push to your branches and contact someone from the owners team in the relevant issue.
- [`master`](https://github.com/wrye-bash/wrye-bash/tree/master): the production branch, contains stable releases. Use it as reference
