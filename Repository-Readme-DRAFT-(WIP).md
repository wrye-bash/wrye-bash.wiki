This is a wip Readme.md describing the repo - when done commit to the repo root (by .git/) and delete this page !

Wrye Bash
=========

TODO FLOAT THE IMAGE + RESIZE IT

<div style="float: right">
<img style="display: block; max-width:150px; max-height:150px;" src="https://raw.github.com/wrye-bash/wrye-bash/dev/Mopy/bash/images/readme/installers-1.png-DISABLED"
alt="wryebashscreenie" />
</div>

###About

This is a fork of the Wrye Bash related code from http://sourceforge.net/p/oblivionworks/code/HEAD/tree/. The `dev` branch forks at the SVN 3177 trunk revision.

###Installation

Refer to the readmes[TODO:LINK] for detailed instructions. The software required for running Wrye Bash is:

- A game to manage (currently Oblivion or Skyrim)

* Python 2.7 (latest 2.7 is recommended): http://www.python.org/

* wxPython 2.8.12.1 Unicode (do **not** get a newer version): [wxPython](http://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/wxPython2.8-win32-unicode-2.8.12.1-py27.exe "wxPython 2.8.12.1")

* pywin32 build 218 or newer for your Python: https://sourceforge.net/projects/pywin32/files/pywin32/

* comtypes 0.6.2 or later for your Python: https://sourceforge.net/projects/comtypes/files/comtypes/

Some branches may have experimental work going on, in an effort to have Wrye Bash work on newer and better versions of the libraries we use:

* [Python 3.3+](http://http://www.python.org/)

* wxPython Classic 3.0(Preview Build fixes compiled issues on MSWindows until main wxPython page gets updated): http://wxpython.kosoftworks.com/preview/20140104/

* wxPython Project Phoenix(works with Python3) if developing for the phoenix refactoring: http://wxpython.org/Phoenix/snapshot-builds/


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
      <strong><a href="/wrye-bash/wrye-bash/wiki/%5Bgithub%5D-Branching-and-merging-to-dev-using-rebase">[github] Branching and merging to dev using rebase</a></strong>
    </li>
    <li>
      <strong><a href="/wrye-bash/wrye-bash/wiki/%5Bdev%5D-Coding-Style">[dev] Coding Style</a></strong>
    </li>
  </ul>

###Main Branches

- [`dev`](https://github.com/wrye-bash/wrye-bash/tree/dev): the main development branch - approved commits end up here. _Do not directly push to this branch_ - push to your branches and contact someone from the owners team in the relevant issue.
- [`master`](https://github.com/wrye-bash/wrye-bash/tree/master): the production branch, contains stable releases. Use it as reference
