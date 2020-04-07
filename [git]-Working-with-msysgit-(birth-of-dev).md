## Note: msysgit [has been deprecated](https://github.com/msysgit/msysgit) in favor of [Git for Windows](https://gitforwindows.org/)!

Posting my experience on creating the `dev` branch both to have this documented and also as an example of workflow using the [msysgit package](http://msysgit.github.io/) - that is the "official" port of git to Windoz. Most of the work is done on `gitk --all` and `git gui` - git Bash is used to issue the `rebase` command. Using gitk (that is The Tree) you have a clear picture of what's going on. So after a fresh clone in gitk :

![gitk --all](images/1.jpg)

Create `dev` branch on the selected commit:

![gitk branch](images/2.jpg)

Result:

![gitk branch](images/3.jpg)

Then checkout your branch and rebase it on `dev`:

	MrD@MRSD /c/dropbox/eclipse_workspaces/python/wrye-bash (lojack-remove-updater)
	# notice the branch we're on (lojack-remove-updater)
	$ git rebase dev
	First, rewinding head to replay your work on top of it...
	Applying: Remove all references to the Bash auto-updater
	Applying: remove svn related code (checking revision if running Bash from within
	 a SVN repo)

Check the result of the rebase on gitk:

![rebase result](images/4 result of rebase.jpg)

Then merge the branch you're interested in `-no-ff` (except if a couple commits):

	MrD@MRSD /c/dropbox/eclipse_workspaces/python/wrye-bash (lojack-remove-updater)
	$ git checkout dev
	Switched to branch 'dev'

	MrD@MRSD /c/dropbox/eclipse_workspaces/python/wrye-bash (dev)
	$ git merge --no-ff lojack-remove-updater
	Merge made by the 'recursive' strategy.
	 Mopy/Docs/Wrye Bash Advanced Readme.html |    2 -
	 Mopy/Wrye Bash Launcher.pyw              |    5 -
	 Mopy/bash/bash.py                        |   66 +-
	 Mopy/bash/basher.py                      | 1006 +-----------------------------
	 Mopy/bash/bweb.py                        |  255 --------
	 5 files changed, 31 insertions(+), 1303 deletions(-)

`dev` is born:

![merge result](images/5 merge no-ff result.jpg)

Now `master` - I have to checkout a local branch for the remote one:

![master local](images/7 checkout master.jpg)

And now _while I have checked out `master`_ I choose the commit I want to reset the branch to:

![rebase result](images/8 reset.jpg)

This stuff can also be done via the console but better safe than sorry - as the next screen can really spoil the party:

![rebase result](images/9 reset HARD.jpg)

`master` is born (based on last SVN commit):

![rebase result](images/10 reset HARD result.jpg)

Finally push. Did it via the gui this time - notice the force checkbox for master, for the first and last
time _evah_:

![rebase result](images/11 PUSH FORCE.jpg)
