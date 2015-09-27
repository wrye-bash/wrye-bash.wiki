NB: We only support the msysgit suite - any support requests should be for that platform.

So you have a fork of `wrye-bash/wrye-bash`, and you want to do some work on it.  This guide will walk you
through mainly using the git Bash command window but you must at all times have the tree open with `gitk --all &`.
Some actions are much more easily (and correctly) performed by this wonderful tool.

First off, just like in the main repo, you shouldn't be pushing commits to either `dev` or `master` ever.  This is even more true in your fork, as you should be merging your branches into the main repo's `dev` branch via pull requests, and not merging them into your own `dev` branch.

### Syncing with the main repository
So you've been working on your branches, adding fixes and enhancements, but now you want to get all the good action
that's been going on in the main repository as well.  How do you do this?

#### 0. First, setup wrye-bash/wrye-bash as a remote for your repository.
This step only needs to be performed once.  After you have the remotes set up properly, only steps 1-3 below need to be performed.

```
git remote add upstream https://github.com/wrye-bash/wrye-bash.git
```

#### 1. Pull updates from upstream

`git fetch upstream`

Fire up `gitk --all &` and have a look at the `remote\upstream\<branch>` that git Bash reported fetched.

#### 2. Update your dev on the upstream dev

You now must sync your local `dev` branch with the upstream one - if you have not (erroneously) committed
on your local dev this is as simple as:
```
$ git checkout dev
$ git pull upstream dev # will fast forward merge your (clean) local dev to upstream/dev
```
You can issue above two commands instead of fetch if your dev is clean - be sure to always look at the tree with gitk
_If however you have committed in your local dev __do not issue `git pull` as above___. First repair your local dev:

  1. right click on the local dev HEAD in gitk and choose create new branch - 
name it something like 'my-commits-on-dev-that-shouldnt-be-here`
  2. click on the commit on dev before your commits (that is the last commit on dev you pulled from upstream)
and choose 'Reset dev branch to here' > Hard (dev must be checked out - be sure you have no uncommitted stuff).

Then pull.

Finally, you can push the updated `dev` branch to your fork.

`$ git checkout dev # if not already`
`$ git push origin dev # origin is your fork`

#### 3. Update other upstream branches

To be completely synced with `wrye-bash/wrye-bash`, you need to rebase every branch that exists locally and tracks
an upstream branch (that had new commits fetched) in this way.

If one of the upstream branches (say a `devname-` branch you track) had its history rewritten you may want to
perform these extra steps:

1. Checkout a new branch over your local branch just for backup purposes (you may omit this step)

  ![clipboard02](https://cloud.githubusercontent.com/assets/1365079/10123058/e84dc04e-652d-11e5-9e7a-afc03032a9c3.jpg)

2. checkout your local branch (in this case `200-argparse`)

  ![clipboard03](https://cloud.githubusercontent.com/assets/1365079/10123075/35418e62-652e-11e5-8f5b-44c75e362b8a.jpg)

3. Right click on the upstream branch and choose Reset 200-argparse branch to here > Hard (_be sure to do this
on a clean tre - refresh gitk (hit F5) before any `reset --hard` __there is no gong back___).

 ![clipboard05](https://cloud.githubusercontent.com/assets/1365079/10123096/06c635aa-652f-11e5-95e0-917c45537fdd.jpg)

4. Done:

  ![clipboard08](https://cloud.githubusercontent.com/assets/1365079/10123110/95d042e0-652f-11e5-9c7a-593f8d48722f.jpg)

Push your new local 200-argparse branch to your origin - almost always a force push in this case

  In practice, you really only need to rebase the branches that you are working with at this time.  Usually this means rebase `dev` on upstream's `dev`, and then rebase your branches you're working on.

#### 4. Rebase your branches

Now, you can finally rebase the branches you're working on.  You will want to rebase off whichever branch you
initially branched off of (usually `dev` but if you branched off a branch that was forced updated upstream
be sure to first rebase the local branch that tracks it).  For example, if you had a branched called `me-190-sizers`, you would first switch to the branch, then rebase, and force push to your fork.  In this case, a forced push is almost always required, because your local copy will now contain new commits from `dev`.

    $ git checkout me-190-sizers
    $ git rebase --interactive dev # time to clean up - read up on the wiki - dev updated in step 2
    $ git push -f origin me-190-sizers

Another example - if you had a branch based on `utumno-wip` and this branch was rewritten upstream and you
correctly updated it in step two (so you now have a utumno-wip local branch that mirrors upstream) and if you
have a local branch, say 'me-on-utumno-wip', you can (and should) rebase your branch on new local utumno-wip

    $ git rebase --interactive --onto utumno-wip <SHA1> me-on-utumno-wip

where commits SHA1 (excluded) to the HEAD of me-on-utumno-wip will be rebased only. read up on rebase and good luck with conflicts - _rebase often_ ;)


