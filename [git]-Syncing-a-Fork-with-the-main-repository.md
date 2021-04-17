NB: We only support the msysgit suite - any support requests should be for that platform.

*It is highly recommended that you first read the instructions on the
[[dev] Set up Pycharm for wrye bash](/wrye-bash/wrye-bash/wiki/%5Bdev%5D-Set-up-Pycharm-for-wrye-bash)
page to set up PyCharm with the right settings for WB development.*

So you have a fork of `wrye-bash/wrye-bash`, and you want to do some work on it.  This guide will walk you
through mainly using the git Bash command window but you must at all times have the tree open with `gitk --all &`.
Some actions are much more easily (and correctly) performed by this wonderful tool.

First off, just like in the main repo, you shouldn't be pushing commits to either
 `dev` or `master` ever.  This is even more true in your fork, as you should have
 your branches merged into the main repo's `dev` branch, and not into your own
 `dev` branch.

### Syncing with the main repository

It can't be overstated that you should sync with the main repository (the 'upstream') _as soon as there are changes_.
This way you can rebase your work on current dev (and any other branches you branch off) _and solve conflicts
early_.

So you've been working on your branches, adding fixes and enhancements, but now you want to get all the good action
that's been going on in the main repository as well.  How do you do this?

#### 0. Setup wrye-bash/wrye-bash as a remote for your repository.
This step only needs to be performed once.  After you have the remotes set up properly, only steps 1-4 below need to be performed.

```
git remote add upstream https://github.com/wrye-bash/wrye-bash.git
```

**While we're here:** if you have not done so yet, setting `git config --global pull.ff only`
is a real lifesaver. See also [[git] Tips](/wrye-bash/wrye-bash/wiki/%5Bgit%5D-Tips) for some
more git tips.

Now you need to perform steps 1-4 _in order_.

#### 1. Pull updates from upstream

```
git fetch upstream
```

Fire up `gitk --all &` and have a look at the `remote\upstream\<branch>` that git Bash reported fetched.

#### 2. Update your dev on the upstream dev

You now must sync your local `dev` branch with the upstream one - if you have not (erroneously) committed
on your local dev this is as simple as:
```
git switch dev
git pull upstream dev # will fast-forward merge your (clean) local dev to upstream/dev
```
You can issue above two commands instead of fetch if your dev is clean - be sure to always look at the tree with gitk.

If you *have* erroneously committed to your local dev, then `git pull` will fail
(assuming you set `pull.ff` correctly, as you should have done in step 0). In that
case, first fix your dev:

  1. right click on the local dev HEAD in gitk and choose create new branch -
name it something like 'my-commits-on-dev-that-shouldnt-be-here`
  2. click on the commit on dev before your commits (that is the last commit on dev you pulled from upstream)
and choose 'Reset dev branch to here' > Hard (dev must be checked out - be sure you have no uncommitted stuff).

Then pull.

Finally, you can push the updated `dev` branch to your fork.
```
git switch dev # if not already
git push origin dev # origin is your fork
```

#### 3. Update other upstream branches

To be completely synced with `wrye-bash/wrye-bash`, you need to rebase every branch that exists locally and tracks
an upstream branch (that had new commits fetched) in this way.

If one of the upstream branches (say `200-argparse`) had its history rewritten you may want to
perform these extra steps:

1. Checkout a new branch over your local branch just for backup purposes (you may omit this step)

  ![clipboard02](images/fork-guide/Clipboard02.jpg)

2. Checkout your local branch (step above omitted)

  ![clipboard03](images/fork-guide/Clipboard03.jpg)

3. Right click on the upstream branch and choose Reset 200-argparse branch to here > Hard (_be sure to do this
on a clean tree - refresh gitk (hit F5) before any `reset --hard` __there is no going back___).

 ![clipboard05](images/fork-guide/Clipboard05.jpg)

4. Done:

  ![clipboard08](images/fork-guide/Clipboard08.jpg)

Push your new local 200-argparse branch to your fork - almost always a force push in this case

  In practice, you really only need to rebase the branches that you are working with at this time.  Usually this means rebase `dev` on upstream's `dev`, and then rebase your branches.

#### 4. Rebase your branches

Now, you can finally rebase the branches you're working on.  You will want to rebase off whichever branch you
initially branched off of (usually `dev` but if you branched off a branch that was forced updated upstream
be sure to first rebase the local branch that tracks it).  For example, if you had a branch called `me-190-sizers`, you would first switch to the branch, then rebase, and force push to your fork.  In this case, a forced push is almost always required, because your local `me-190-sizers` will now contain new commits from `dev`.

    git switch me-190-sizers
    git rebase --interactive dev # time to clean up - local dev updated in step 2
    git push -f origin me-190-sizers

Another example - if you had a branch based on `utumno-wip` and this branch was rewritten upstream and you
correctly updated it in step two (so you now have a utumno-wip local branch that mirrors upstream) and if you
have a local branch, say 'me-on-utumno-wip', you can (and should) rebase your branch on new local utumno-wip

    git rebase --interactive --onto utumno-wip <SHA1> me-on-utumno-wip

where commits SHA1 (excluded) to the HEAD of me-on-utumno-wip will be rebased only. Read up on rebase and good luck with conflicts - _rebase often_ ;)
