This page documents the road from having a complete conversion of the SVN Wrye Bash trunk on Git, through cleaning out everything we don't want in it, and adding the branches we want transferred, through to the desired end result.

This page is currently a WIP.

### Converting the trunk

I didn't do this, that was thanks to Utumno. For brevity, I'll call this repository, which contains the full history of the SVN trunk, `file://svn.git` in this wiki page.

### Converting Sharlikran's Branches

#### Getting them from SVN


#### Fixing Orphaned State

### Cleaning Out Unwanted Files

```
git filter-branch --force --index-filter "git rm -r --cached --ignore-unmatch experimental screenshots scripts/dist/* NexusDescriptionPages 'Bug List thread Starter - *' 'Forum thread starter - *' 'Thread History.txt' unicode_guidlines.txt scripts/generate_second_post scripts/generate_second_post.bat scripts/second_post_template.xsl scripts/test scripts/convert_translator_format.py scripts/installers.py" --prune-empty --tag-name-filter cat -- --all
```

Delete `.git/regs/original`.

```
git reflog expire --expire=now --all
git gc --aggressive --prune=now
```

### Adding Tags

While `git-svn` can detect tags, it implements them in Git as remote branches, which isn't fantastic. It doesn't really matter though, because Utumno didn't push them to the online repository, and I couldn't get `git-svn` to work properly with tags. As such, I came up with a different method for implementing them.

What I did was this:

1. For each tag listed [here](http://sourceforge.net/p/oblivionworks/code/HEAD/tree/Tags/Wrye%20Bash/), note the revision at which it was created.
2. In the Git repository, checkout the `master` branch, and use `git log --grep=@<svn revision>` to find the corresponding revision in Git. The command would turn up no results for the SVN revisions obtained in step 1, but by going to earlier revisions it was possible to find the latest revision in the trunk from which the tag was created.
3. For each SVN tag, create a Git tag using `git tag -a <tag name> -m <message> <revision sha>`.

### Creating Satellite Repositories

1. Grab a copy of the full history repository: `git clone file://svn.git`
2. Filter out the unwanted files. For the `meta` repository, this was   
```
git filter-branch --force --index-filter "git rm -r --cached --ignore-unmatch experimental Mopy scripts unicode_guidlines.txt .gitignore .gitattributes .project .pydevproject" --prune-empty --tag-name-filter cat -- --all
```   
For the `dev-tools` repository, this was:
```
git filter-branch --force --index-filter "git rm -r --cached --ignore-unmatch experimental Mopy NexusDescriptionPages screenshots scripts/build scripts/dist scripts/Build* scripts/generate* scripts/mk* scripts/package_for_release.py scripts/second_post_template.xsl scripts/zipextimporter.py 'Bug List thread Starter - *' 'Forum thread starter - *' 'Thread History.txt' unicode_guidlines.txt  .gitignore .gitattributes .project .pydevproject" --prune-empty --tag-name-filter cat -- --all
```

3. Delete `.git/regs/original`.

```
git reflog expire --expire=now --all
git gc --aggressive --prune=now
```

4. Now all the branches are cleaned up, but they're all likely to be identical, since both repositories contain rarely-touched files. Run `git branch -a` to see the list of branches, and diff them all to see if any are worth keeping, using `git diff master...origin/<branch name>`. Delete any that aren't worth keeping using `git branch -d -r origin/<branch name>`.

4. Now we're only left with the branches we need, so create local branches for any tracking branches that don't have one, using `git checkout <branch name>`.

5. Change the remote URL: `git remote set-url origin <url>`

6. Push repository: `git push origin --all`

### Adding Git Config Files

I just used GitHub for Windows' recommended files and committed them.