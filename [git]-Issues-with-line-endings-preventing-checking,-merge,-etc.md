**EDIT 2018.12.26**

New commits after https://github.com/wrye-bash/wrye-bash/commit/bc57d732190629187f94149d6cd328be452de495
should work but checking
out older may result in those unresetable line endings - especially on linux/macosx
`git rm -r . --cached -q && git reset --hard` does not do anything. Solution:

```
$ cat .git/info/attributes
"Mopy/Docs/Bash Readme Template.html" -text
```

and rest of files as needed. See my answer [here](https://stackoverflow.com/a/53937415/281545) for details

----

I recently had this issue myself.  The symptoms:
- Text-type files that you have made no changes to, show up as having changes and needing committing.  When viewed in a diff however, no changes are noted.
- Attempting to switch to a different branch returns an error, telling you to `git stash` your local changes before switching.
- Attempting to merge with another branch give the same error.
- Usually happens when switching to an older branch, to do some work on it (for example `master`).
- Trying to `git revert` the changes does nothing.  The files still show up as modified in some parts of git.

Now, the notable thing about this error is that it's very hard to switch into a good working branch.  Not only that, but no amount of twiddling with your git config will make the line endings match up with what they should be.  In fact, the line endings only seem to trigger "differences" in some *parts* of git, and not others.

### The Solution:
Navigate to your `.git` folder, and delete the `index` file.  Then re-checkout the branch you are trying to work on, possibly doing a force checkout and override local branch if it exists.

Another solution is to issue `git rm -r . --cached -q && git reset --hard` - see our git tips page for an alias. _Be sure you have no changes you want to keep !_

What's going on here is conflicting `.gitattributes` files between the two different branches.  When you swap to the other branch, the `.gitattributes` file isn't fully re-scanned.  For example, TortoiseGit seems to reparse it, so the files all have the 'non-modified' overlay icon.  However the git executable still thinks they're modified.  As stated above, even doing a revert on the files does not exit out the changes.  This is because the part of git that is responsible for handling the line endings is still going off the old `.gitattributes` file that was previously loaded (the information is cached in the `index` file, that's why we deleted it), for checking the files out, but is going off of the new one for detecting changes.  Deleting `.git/index` forces git to rescan all the local files and use the `.gitattributes` file that is in the current branch to do so.  This will let you do what you intended initially: merge, checkout, etc.

### Another possible solution

(Note: this has only been tested on Linux so far, and with plain commandline git.)

1. Open the `.gitattributes` file and find the line that matches the file with the broken line endings. If this is an html file, the line probably looks something like `*.html text`.
2. Change the `text` part in that line to the line endings the file in question actually has, for example `eol=crlf`, so the line looks like `*.html eol=crlf`. Another option might be `*.html eol=lf`. See  for [the gitattributes docs](https://git-scm.com/docs/gitattributes#_effects) more info.
3. Save the file and run `git status`. This should get git to reload the gitattributes file and the broken file should not show as modified. If it still shows, try another `eol=` value.
4. Revert the changes to the `.gitattributes` file.
5. _Avoid the broken file like the plague! In some editors, even opening it will trigger git to flag it again and you'll have to do this all over again._

### Solution #3

(Note: this has been tested on Linux (Ubuntu and Arch) and Windows and plain commandline git.)

Not a permanent solution but a quick fix that works 99% of the time:

1. Take note of the file extensions of these annoying files.
2. Open the `.gitattributes` file and, at the end of the file, add each file extension in a separate line as such: `*.txt binary`, replacing `txt` with the correct extension.
3. Save and close the `.gitattributes` file.
4. Run `git status` and make sure the only change left is the `.gitattributes`.
5. Now run `git checkout -- .` to reset all changes.
6. Quickly rebase and avoid git rescanning your files!

### Final Solution

If all else fails, commit those pesky files, rebase without editing this last commit (keep it at the end!) and when you're done rebasing run `git reset HEAD^` to get rid of it. This is the least permanent solution but is guaranteed to work.