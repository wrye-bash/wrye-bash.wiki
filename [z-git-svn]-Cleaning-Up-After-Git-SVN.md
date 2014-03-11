This page documents the road from having a complete conversion of the SVN Wrye Bash trunk on Git, through cleaning out everything we don't want in it, and adding the branches we want transferred, through to the desired end result.

It starts with a full `git-svn` clone of the Wrye Bash trunk, which was performed by Utumno (that step is not detailed here) who then kept `git svn rebase` the master branch periodically, so when the procedure below was performed the HEAD of the master branch in the git-svn clone corresponded to the SVN revision 3177.

### Adding Sharlikran's Branches

Sharlikran wanted his branches `dev-sharlikran` and `305` to be transferred across to the Git repository. This was done using the following commands, with the SVN at revision 3220:

```
git svn init svn://svn.code.sf.net/p/oblivionworks/code/Branches/Wrye%20Bash/<branch name>
git svn fetch
git checkout git-svn
git checkout -b 305
```

This converted the Subversion branches to local Git branches. However, these branches were unrelated to `master`, instead being 'orphaned' or 'hanging' branches. To resolve this, the Git revision corresponding to the SVN revision they were branched off was found using `git log --grep=@<svn revision>`. The following code was then run.


```
git checkout <branch root commit>
git reset --soft <master branch point>
git commit -C HEAD@{1}
git rebase --onto HEAD <branch root commit> <branch name>
```

This essentially replaced the branch's first commit with one that tied back into master. However, this commit now consisted of all the files being deleted then added again - probably due to line ending differences. To solve this, an interactive rebase was performed starting 2 commits earlier, and the 'problem commit' was removed.

### Correcting Authors

There is a mismatch between the author names and emails from the SVN-imported commits and the native Git commits - this could have been corrected by using the correct names and emails in the `git-svn` `authors-with-emails.txt` file, but post-conversion, it can still be corrected using `filter-branch`.

First, list authors with `git log --all --format='%an' | sort -u`, replacing `%an` with `%cn`, `%aE`, %cE` for committer name, author email and committer email.

To match up names and emails with the ones used for Git, browse for a contributor's commit on GitHub and add `.patch` to the URL - this produces a patch file, which includes the contributor's name and email as used by Git. For contributors with no GitHub account, just use their name and an `@refactor_bash.com` email address.

Then edit the script given [here](https://help.github.com/articles/changing-author-info) to change author and committer names and emails individually, and fill it with the mappings below. Also add ` --tag-name-filter cat -- --all` to the end of the script to ensure that any tags present are also rewritten, and that all branches are rewritten.

#### Names

```
d4id4los                -> Daidalos
danielhmpdx16@gmail.com -> Sharlikran
pacmorrowind            -> Nick Wilde
rlibiez                 -> Arthmoor
sharlikran              -> Sharlikran
```

#### Emails

```
avorum@c80116c5-1073-4541-b2a9-63b9fd661f84     -> avorum@refactor_bash.com
d4id4los@refactor_bash.com                      -> daidalos1337@gmail.com
lojack5@c80116c5-1073-4541-b2a9-63b9fd661f84    -> lojo.jacob@gmail.com
lojack5@refactor_bash.com                       -> lojo.jacob@gmail.com
M3rl4ny#                                        -> danielhmpdx16@gmail.com
pacmorrowind@refactor_bash.com                  -> design@briarmoon.ca
preacui@c80116c5-1073-4541-b2a9-63b9fd661f84    -> preacui@refactor_bash.com
rlibiez@refactor_bash.com                       -> arthmoor@gmail.com
sharlikran@c80116c5-1073-4541-b2a9-63b9fd661f84 -> danielhmpdx16@gmail.com
sharlikran@refactor_bash.com                    -> danielhmpdx16@gmail.com
WrinklyNinja@refactor_bash.com                  -> wrinklyninja1@gmail.com
```

### Renaming branches

The repository branches were then renamed to fit with this repository's [[naming scheme|[github]-Branching-Model-&-Using-The-Repository]], using the `git branch -m <old name> <new name>` command.

At this point, two copies of the repository were made, to later create the satellite repositories from.

### Cleaning Out Unwanted Files

The following commands were used to purge the repository of all the files we didn't want in it.

```
git filter-branch --force --index-filter "git rm -r --cached --ignore-unmatch experimental screenshots scripts/dist/* \
NexusDescriptionPages 'Bug List thread Starter - *' 'Forum thread starter - *' 'Thread History.txt' unicode_guidlines.txt \
scripts/generate_second_post scripts/generate_second_post.bat scripts/second_post_template.xsl scripts/test \
scripts/convert_translator_format.py scripts/installers.py\
" --prune-empty --tag-name-filter cat -- --all
git rm -rf .git/regs/original
git reflog expire --expire=now --all
git gc --aggressive --prune=now
```

### Adding Tags

While `git-svn` can detect tags, it implements them in Git as remote branches, which isn't fantastic. It doesn't really matter though, as the tags Utumno converted weren't pushed to the online repository, and attempts to re-convert them failed. As such, a different method was used:

1. For each tag listed [here](http://sourceforge.net/p/oblivionworks/code/HEAD/tree/Tags/Wrye%20Bash/), find the revision with which it was created. That's not always the same as the most recent previous trunk revision, as sometimes tags were added much later than release happened.
2. In the Git repository, checkout the `master` branch, and use `git log --grep=@<svn revision>` to find the corresponding revision in Git.
3. For each SVN tag, create a Git tag using `git tag -a <tag name> -m <tag name> <revision sha>`.
4. Push the changes to the remote repository using `git push --tags origin`

### Creating Satellite Repositories

The satellite repositories `meta` and `dev-tools` were created using the repository copies made earlier.

1. Filter out the unwanted files. For the `meta` repository, this was   

    ```
    git filter-branch --force --index-filter "git rm -r --cached --ignore-unmatch experimental Mopy scripts unicode_guidlines.txt .gitignore .gitattributes .project .pydevproject" --prune-empty --tag-name-filter cat -- --all
    git rm -rf .git/regs/original
    git reflog expire --expire=now --all
    git gc --aggressive --prune=now
    ```   

    For the `dev-tools` repository, this was:

    ```
    git filter-branch --force --index-filter "git rm -r --cached --ignore-unmatch experimental Mopy NexusDescriptionPages screenshots scripts/build scripts/dist scripts/Build* scripts/generate* scripts/mk* scripts/package_for_release.py scripts/second_post_template.xsl scripts/zipextimporter.py 'Bug List thread Starter - *' 'Forum thread starter - *' 'Thread History.txt' unicode_guidlines.txt  .gitignore .gitattributes .project .pydevproject" --prune-empty --tag-name-filter cat -- --all
    git rm -rf .git/regs/original
    git reflog expire --expire=now --all
    git gc --aggressive --prune=now
    ```

2. Now all the branches are cleaned up, but they're all likely to be identical, since both repositories contain rarely-touched files. Run `git branch -a` to see the list of branches, and diff them all to see if any are worth keeping, using `git diff master...origin/<branch name>`. Delete any that aren't worth keeping using `git branch -d -r origin/<branch name>`.

3. Now we're only left with the branches we need, so create local branches for any tracking branches that don't have one, using `git checkout <branch name>`.

4. Change the remote URL: `git remote set-url origin <url>`

5. Push repository: `git push origin --all`

6. In GitHub for Windows, I added the recommended `.gitignore` and `.gitattributes` files.