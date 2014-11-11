I recently had this issue myself.  The symptoms:
- Text-type files that you have made no changes to, show up as having changes and needing committing.  When viewed in a diff however, no changes are noted.
- Attempting to switch to a different branch returns an error, telling you to `git stash` your local changes before switching.
- Attempting to merge with another branch give the same error.
- Usually happens when switching to an older branch, to do some work on it (for example `master`).
- Trying to `git revert` the changes does nothing.  The files still show up as modified in some parts of git.

Now, the notable thing about this error is that it's very hard to switch into a good working branch.  Not only that, but no amount of twiddling with your git config will make the line endings match up with what they should be.  In fact, the line endings only seem to trigger "differences" in some *parts* of git, and not others.

### The Solution:
Navigate to your `.git` folder, and delete the `index` file.  Then re-checkout the branch you are trying to work on, possibly doing a force checkout and override local branch if it exists.

Another solution is to issue `git rm -r . --cached -q && git reset --hard` = see our git tips page for an alias. _Be sure you have no changes you want to keep !_

What's going on here is conflicting `.gitattributes` files between the two different branches.  When you swap to the other branch, the `.gitattributes` file isn't fully re-scanned.  For example, TortoiseGit seems to reparse it, so the files all have the 'non-modified' overlay icon.  However the git executable still thinks they're modified.  As stated above, even doing a revert on the files does not exit out the changes.  This is because the part of git that is responsible for handling the line endings is still going off the old `.gitattributes` file that was previously loaded (the information is cached in the `index` file, that's why we deleted it), for checking the files out, but is going off of the new one for detecting changes.  Deleting `.git/index` forces git to rescan all the local files and use the `.gitattributes` file that is in the current branch to do so.  This will let you do what you intended initiall: merge, checkout, etc.