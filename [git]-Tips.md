The commands are typed in the msysgit Bash window.

- **pull.ff only**

        git config --global pull.ff only

  That way you will never get bogus merge commits from `git pull`.
  Turns a timebomb into a nice shortcut.

- **List files**:

        git ls-tree -r dev --name-only

- **[Enable git rerere](https://medium.com/@porteneuve/fix-conflicts-only-once-with-git-rerere-7d116b2cec67#.3y5c11hd3)** (stands for [reuse recorded resolution](https://www.kernel.org/pub/software/scm/git/docs/git-rerere.html)):

        git config --global rerere.enabled true

  This will remember the resolution you made for a conflict and reapply it when you perform
an identical rebase. If you recorded one wrong resolution you can always [forget it](http://stackoverflow.com/a/5521483/281545).

- **git config merge.conflictStyle diff3**

  Shows the common ancestor as well when displaying a merge conflict. Why this isn't the default, I don't know.

		<<<<<<< HEAD
			MelDecalData, MelDescription
		||||||| parent of 341db5357... Deduplicate ETYP subrecords
			MelDescription
		=======
			MelDescription, MelLists
		>>>>>>> 341db5357... Deduplicate ETYP subrecords


- **git reflog**

  Git keeps unreachable objects around for a while and lists the SHAs of all recent objects that you worked on here.
  If you accidentally hard-reset, fetch-prune, etc. some important work, you can recover it using these SHAs.
  Learn it and love it. It will save your life one day :)

- __[Compare two commits in gitk](http://stackoverflow.com/a/17549542/281545)__

  ![gitk compare commits](http://i.stack.imgur.com/ovd60.jpg)

- __[Set up an editor for git Bash](http://stackoverflow.com/a/773973/281545)__ (unless you're fine with vim of course ;))

  Do it! It is essential to use git rebase and if you can't use vim you won't be able.
Essentially you just need to issue :

        git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"

  (for Notepad++ for instance) but see [here](http://stackoverflow.com/questions/10564/how-can-i-set-up-an-editor-to-work-with-git-on-windows/773973#773973) for latest updates and more flexible ways.

- __[Show all changed files between two commits](http://stackoverflow.com/a/1552353/281545)__

   `git diff --name-only SHA1 SHA2`

  [If you want also to see the status](http://stackoverflow.com/a/822859/281545) (modified, deleted, added)

  `git diff --name-status SHA1 SHA2`

  [And to see lines added or deleted](http://stackoverflow.com/questions/4822471/count-number-of-lines-in-a-git-repository)

  `git diff --stat SHA1 SHA2`
  the SHAs can actually be branch names as in `git diff --stat master dev`

  Bonus: [Exclude a directory from git diff](http://stackoverflow.com/a/29374503/281545):

  `git diff --stat dev -- . ':!/Mopy/Docs/*'`  

- Sometimes (sometimes) ___line ending differences___ occur in the working tree that one can't stash, reset [etc](http://stackoverflow.com/questions/21122094/git-line-endings-cant-stash-reset-and-now-cant-rebase-over-spurious-line-en).
This should be less of an issue since
https://github.com/wrye-bash/wrye-bash/commit/bc57d732190629187f94149d6cd328be452de495 - see our
[wiki](https://github.com/wrye-bash/wrye-bash/wiki/%5Bgit%5D-Issues-with-line-endings-preventing-checking,-merge,-etc)

  Then (__only__ if you understand what the commands below are doing)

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

- ##### Copying commit information

  I had to merge an old pull request - after I created a merge commit
  (with parents the dev branch and the pull request commit)
  [I issued](http://stackoverflow.com/a/9229393/281545):

      git cherry-pick -m 1 <sha-of-merge-commit> # on dev
      # `-m 1` specifies parent dev commit

  to cherry pick the merge commit on dev . However, the merge commit
  had me as the author. [Fix](http://stackoverflow.com/a/10237105/281545):

      git commit -C <sha-of-pull-request-commit> --amend # on dev

- ##### Excluding files locally

  You may want to exclude files or directories locally - use the `.git/info/exclude` file. It has exactly the same syntax as the .gitignore file and comes very handy when you have files you want to exclude locally. You can copy paste the filename from git gui as above (where the file will appear as untracked) and issue:

         echo "junk filename with spaces" >> .git/info/exclude
  

- ##### Recovering from a (mild) upstream rebase

  I had to recover from an upstream rebase (the #78) and I hadn't done this before. `git pull` by default force updates the local refs to the remote branches.

		Welcome to Git (version 1.8.5.2-preview20131230)

		$ git pull
		# ...
		 + ca25062...b62b479 dev        -> origin/dev  (forced update)
		# ...

  I had to manually reset my local tracking branches to the remote ones - I did it conveniently in gitk. In the process I realized that I had a lot of stale remote branches - [to clear them](http://stackoverflow.com/a/3184742/281545):

- ##### Clear (aka prune) deleted remote branches

	```
	$ git remote prune origin --dry-run
	Pruning origin
	URL: git@github.com:wrye-bash/wrye-bash.git
	 * [would prune] origin/lojack-fix-bug-87
	 * [would prune] origin/lojack-fix-bug-91
	 * [would prune] origin/lojack-fix-bug-98
	```
  `--dry-run` is always a good idea - omit it and go for it. Other solutions described [here](http://stackoverflow.com/a/3184742/281545) - `git branch -rd origin/branchname` would come handy.  
  In most cases `git pull --prune` would suffice.  
  To actually delete a _remote branch_ (in github) [use](http://stackoverflow.com/questions/2003505/delete-a-git-branch-both-locally-and-remotely) `git push origin --delete <branchName>`

- ##### Alias for running gitk & git gui at once

  If you find yourself using gitk and git gui commands a lot (you should!) [here is an alias](http://stackoverflow.com/questions/17549670/git-alias-for-starting-gitk-and-git-gui-in-the-background) you could use (in your `~/.gitconfig` file):

	```
	[alias]
		gg = !sh -c ": ; (gitk --all &) ; (git gui &)"
	```
- ##### Alias for running notepad++ right from git Bash

  You should add this to your "C:\Users\User\\.bash_profile":

	```
	alias npp="/c/Program files (x86)/Notepad++/notepad++.exe"
	```
  That's all - now you can easily `$ npp path/to/file` from the git Bash shell.
  Notice you can easily copy the path to the file from git gui:
  ![git gui copy filename](images/git gui copy filename.jpg)

- ##### Lola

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

         `find . -name "*.pyc" -delete`

- [Github Secrets](https://github.com/blog/967-github-secrets) No-Whitespace view is a useful thing to keep in mind if your pet-peev relates to whitespace. Just tack `?w=1` to the URL in github and have whitespace only diffs omitted from the view.

- **[Find any file deleted in any commit in the tree](http://stackoverflow.com/a/36117840/281545)**:

         git log --diff-filter=D --summary | grep "delete mode 100" | cut -c 21- | sort > deleted.txt

- **[Create a branch from git stash](https://git-scm.com/book/en/v1/Git-Tools-Stashing#Creating-a-Branch-from-a-Stash)**

        $ git stash branch testchanges

- Advanced: **[Git interactive rebase: instruct git to resolve conflicts keeping the HEAD version](https://stackoverflow.com/q/37764407/281545)**. As torek the great [comments](https://stackoverflow.com/questions/37764407/git-interactive-rebase-any-way-to-instruct-git-to-resolve-conflicts-keeping-th#comment63003532_37765047) dump the cryptic script from the linked answer:

	```
	git ls-files -u | cut -f2- | uniq | git checkout-index --stdin --stage=all \
	| while read base ours theirs path; do
	        git merge-file --ours \
	                -L "$path" -L o/"$path" -L b/"$path" \
	                -- $ours $base $theirs
	        mv $ours "$path"
	        rm $base $theirs
	done
	```
   run `git rebase -i`, and whenever it stops with conflicts, run the script. Very handy to quickly resolve conflicts from a branch that failed out of sync with upstream

***
