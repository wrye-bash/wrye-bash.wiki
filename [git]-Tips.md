The commands bellow are typed in the msysgit Bash window.

- __[Show all changed files between two commits](http://stackoverflow.com/a/1552353/281545)__

  `git diff --name-only SHA1 SHA2`

 [If you want also to see the status](http://stackoverflow.com/a/822859/281545) (modified, deleted, added)

  `git diff --name-status SHA1 SHA2`

 [And to see lines added or deleted](http://stackoverflow.com/questions/4822471/count-number-of-lines-in-a-git-repository)

  `git diff --stat SHA1 SHA2`
 the SHAs can actually be branch names as in `git diff --stat master dev`

- Sometimes (sometimes) ___line ending differences___ occur in the working tree that one can't stash, reset [etc](http://stackoverflow.com/questions/21122094/git-line-endings-cant-stash-reset-and-now-cant-rebase-over-spurious-line-en). Then (__ONLY__ if you understand what the commands bellow are doing)

  ```
  git rm --cached -r . -q # -q for quiet
  git reset --hard
  ```
  You may need to repeat.
  If you are doing this often consider an alias - add to your `.gitconfig`:

  ```
  [alias]
	crlf = !git rm -r . --cached -q && git reset --hard
  ```
  Now just issue `git crlf` in git bash.

- [Github Secrets] (https://github.com/blog/967-github-secrets) No-Whitespace view is a useful thing to keep in mind if your pet-peev relates to whitespace. Just tack `?w=1` to the URL in github and have whitespace only diffs omitted from the view.

- #####Recovering from a (mild) upstream rebase

  I had to recover from an upstream rebase (the #78) and I hadn't done this before. `git pull` by default force updates the local refs to the remote branches.

		Welcome to Git (version 1.8.5.2-preview20131230)

		$ git pull
		# ...
		 + ca25062...b62b479 dev        -> origin/dev  (forced update)
		# ...

  I had to manually reset my local tracking branches to the remote ones - I did it conveniently in gitk (encountered line endings spurious diffs, used the `git rm cached && reset` tip to overcome). In the process I realized that I had a lot of stale remote branches - [to clear them](http://stackoverflow.com/a/3184742/281545):

- #####Clear (aka prune) deleted remote branches

		$ git remote prune origin   --dry-run
		* [would prune] origin/Metallicow-wx3-0-Classic-Phoenix
		* [would prune] origin/develop
		refs/remotes/origin/HEAD will become dangling!
		* [would prune] origin/lojack-remove-updater
		# ...
		$ git remote prune origin
		$ git remote set-head origin -a
		origin/HEAD set to dev

  Don't be scared by _refs/remotes/origin/HEAD will become dangling_. This is [the default branch on the remote](http://stackoverflow.com/questions/8839958/how-does-origin-head-get-set) - that used to be _develop_ (you are about to prune). You want this to point to current default (`dev`) - that's what the last command is about.  
  In most cases `git pull --prune` would suffice.

- #####Alias for running gitk & git gui at once

  If you find yourself using gitk and git gui commands a lot (you should!) [here is an alias](http://stackoverflow.com/questions/17549670/git-alias-for-starting-gitk-and-git-gui-in-the-background) you could use (in your `~/.gitconfig` file):

	```
	[alias]
		gg = !sh -c ": ; (gitk --all &) ; (git gui &)"
	```
- #####Alias for running notepad++ right from git Bash

  You should add this to your "C:\Users\User\\.bash_profile":

	```
	alias npp="/c/Program files (x86)/Notepad++/notepad++.exe"
	```
  That's all - now you can easily `$ npp path/to/file` from the git Bash shell.
  Notice you can easily copy the path to the file from git gui:
  ![git gui copy filename](images/git gui copy filename.jpg)

- #####Excluding files locally

  You may want to exclude files or directories locally - use the `.git/info/exclude` file. It has exactly the same syntax as the .gitignore file and comes very handy when you have files you want to exclude locally. You can copy paste the filename from git gui as above (where the file will appear as untracked).

- #####Delete remote branches that are no longer there

  What about remote branches you downloaded and are now merged to the main branches or deleted?

	```
	$ git remote prune origin --dry-run
	Pruning origin
	URL: git@github.com:wrye-bash/wrye-bash.git
	 * [would prune] origin/lojack-fix-bug-87
	 * [would prune] origin/lojack-fix-bug-91
	 * [would prune] origin/lojack-fix-bug-98
	```
  `--dry-run` is always a good idea - omit it and go for it. Other solutions described [here](http://stackoverflow.com/a/3184742/281545) - `git branch -rd origin/branchname` would come handy.
 To actually delete a _remote branch_ (in github) [use](http://stackoverflow.com/questions/2003505/delete-a-git-branch-both-locally-and-remotely) `git push origin --delete <branchName>`

- #####Lola

  I do recommend `gitk --all &` for viewing the tree but for the shell crowd there is [lola](http://blog.kfish.org/2010/04/git-lola.html). Just copy the following into ~/.gitconfig for your full color git lola action:

		[alias]
				lol = log --graph --decorate --pretty=oneline --abbrev-commit
				lola = log --graph --decorate --pretty=oneline --abbrev-commit --all
		[color]
				branch = auto
				diff = auto
				interactive = auto
				status = auto

- A [handy way](http://stackoverflow.com/a/785534/281545) to __delete all `.pyc` files__ from the git-bash command line:

  `find . -name "*.pyc" -exec rm {} \;`
