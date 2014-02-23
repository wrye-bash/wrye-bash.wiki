I want to rebase `wrinklyninja-bossv3-support` to take the executables out - first I create a branch off it (in gitk most easily)

![add branch in gitk](images/Clipboard02.gif)

Then I issue `git rebase -i HEAD~5`. My editor opens and it contains:

```
pick 49e968d Installer script changes.
pick c72b46e Darn, added generated files by accident in last commit.
pick 96f2279 Fixed MSVC 2013 redist not being installed if missing.
pick ad954c4 Updated version history for 304.4.
pick 90f17f9 Fixed MSVC 2008 URL and download directories.

# Rebase 647a092..90f17f9 onto 647a092
#
# Commands:
#  p, pick = use commit
#  r, reword = use commit, but edit the commit message
#  e, edit = use commit, but stop for amending
#  s, squash = use commit, but meld into previous commit
#  f, fixup = like "squash", but discard this commit's log message
#  x, exec = run command (the rest of the line) using shell
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out

```
Change to 

```
pick 49e968d Installer script changes.
f c72b46e Darn, added generated files by accident in last commit.
pick 96f2279 Fixed MSVC 2013 redist not being installed if missing.
pick ad954c4 Updated version history for 304.4.
pick 90f17f9 Fixed MSVC 2008 URL and download directories.
```

And let git squash the commits 

```
Welcome to Git (version 1.8.5.2-preview20131230)

MrD@MRSD /c/dropbox/eclipse_workspaces/python/git_svn_WB (b_Rebase_wrinklyninja-
bossv3-support)
$ git rebase -i HEAD~5
[detached HEAD 74f085c] Installer script changes.
 Author: WrinklyNinja <wrinklyninja1@gmail.com>
 1 file changed, 206 insertions(+), 254 deletions(-)
Successfully rebased and updated refs/heads/b_Rebase_wrinklyninja-bossv3-support
.

MrD@MRSD /c/dropbox/eclipse_workspaces/python/git_svn_WB (b_Rebase_wrinklyninja-
bossv3-support)
$ git rebase b304.4
Current branch b_Rebase_wrinklyninja-bossv3-support is up to date.

MrD@MRSD /c/dropbox/eclipse_workspaces/python/git_svn_WB (b_Rebase_wrinklyninja-
bossv3-support)
$ git checkout b304.4
Switched to branch 'b304.4'
Your branch is up-to-date with 'origin/b304.4'.

MrD@MRSD /c/dropbox/eclipse_workspaces/python/git_svn_WB (b304.4)
$ git merge b_Rebase_wrinklyninja-bossv3-support
Updating ae01e00..765c359
Fast-forward
 .gitignore                               |     2 +
 Mopy/Bash Patches/Oblivion/taglist.txt   |  6019 -------------
 Mopy/Bash Patches/Oblivion/taglist.yaml  | 13072 +++++++++++++++++++++++++++++
 Mopy/Bash Patches/Skyrim/taglist.txt     |  8159 ------------------
 Mopy/Bash Patches/Skyrim/taglist.yaml    |  9205 ++++++++++++++++++++
 Mopy/Docs/Wrye Bash Advanced Readme.html |    70 +-
 Mopy/Docs/Wrye Bash General Readme.html  |    65 +-
 Mopy/Docs/Wrye Bash Version History.html |    19 +-
 Mopy/Wrye Bash Debug.bat                 |     4 +-
 Mopy/bash/bapi.py                        |   358 +-
 Mopy/bash/bash.py                        |     2 +-
 Mopy/bash/basher.py                      |    10 +
 Mopy/bash/bass.py                        |     2 +-
 Mopy/bash/bosh.py                        |    33 +-
 Mopy/bash/compiled/boss32.dll            |   Bin 1850368 -> 2139648 bytes
 Mopy/bash/compiled/boss64.dll            |   Bin 2252288 -> 0 bytes
 scripts/build/Wrye Bash.nsi              |   467 +-
 scripts/mktaglist.py                     |   131 +-
 scripts/package_for_release.py           |     2 +-
 19 files changed, 22834 insertions(+), 14786 deletions(-)
 create mode 100644 .gitignore
 delete mode 100644 Mopy/Bash Patches/Oblivion/taglist.txt
 create mode 100644 Mopy/Bash Patches/Oblivion/taglist.yaml
 delete mode 100644 Mopy/Bash Patches/Skyrim/taglist.txt
 create mode 100644 Mopy/Bash Patches/Skyrim/taglist.yaml
 delete mode 100644 Mopy/bash/compiled/boss64.dll

MrD@MRSD /c/dropbox/eclipse_workspaces/python/git_svn_WB (b304.4)
$ git push
Counting objects: 29, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (10/10), done.
Writing objects: 100% (13/13), 3.26 KiB | 0 bytes/s, done.
Total 13 (delta 7), reused 5 (delta 3)
remote: This repository moved. Please use the new location:
remote:   git@github.com:Wrye-Bashers/wrye_bash_refactoring.git
To git@github.com:Utumno/wrye_bash_refactoring.git
   ae01e00..765c359  b304.4 -> b304.4
```


