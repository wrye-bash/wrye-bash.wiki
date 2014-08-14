So you have a fork of `wrye-bash/wrye-bash`, and you want to do some work on it.  This guide will talk about using both the command line to accomplish tasks, as well as using TortoiseGit instead.  All TortoiseGit actions begin with right clicking in explorer in your repository window.

First off, just like in the main repo, you shouldn't be pushing commits to either `dev` or `master` ever.  This is even more true in your fork, as you should be merging your branches into the main repo's `dev` branch via pull requests, and not merging them into your own `dev` branch.

### Syncing with the main repository
So you've been working on your branches, adding fixes and enhancements, but now you want to get all the good action that's been going on in the main repository as well.  How do you do this?

#### 0. First, setup `wrye-bash/wrye-bash` as a remote for your repository.
This step only needs to be performed once.  After you have the remotes set up properly, only steps 1-3 below need to be performed.

| Command Line | TortoiseGit |
|--------------|-------------|
| `git remote add upstream https://github.com/wrye-bash/wrye-bash.git` | <ol><li>Select `TortoiseGit -> Settings`</li><li>Navigate on the left section of the Settings window to `Git -> Remote`</li><li>In the section to the right, enter the following:<ul><li>Remote: `upstream`</li><li>URL: `https://github.com/wrye-bash/wrye-bash.git`</li></li><li>Click `Add New/Save`</li><li>If asked "Do you want to fetch remote branches from the newly added remote?", select `Yes`</li></ol> |


#### 1. Pull updates from `upstream`

| Command Line | TortoiseGit |
|--------------|-------------|
| `git fetch upstream` | <ol><li>Select `Git Sync...`</li><li>Make sure the `Remote URL:` is set to `upstream`</li><li>Click `Pull`</li></ol> |

#### 2. Rebase your `dev` on the upstream `dev`
To be completely synced with `wrye-bash/wrye-bash`, you need to rebase every branch that exists in this way.  In practice, you really only need to rebase the branches that you are working with at this time.  Usually this means rebase `dev` on upstream's `dev`, and then rebase your branches you're working on.

First, ensure you're on the branch you want to work on.  Then, you can rebase the branch on the upstream one. Finally, you can push the updated branch to your fork. If you've been following the branching guidelines for `wrye-bash/wrye-bash`, then you will not need to perform a forced push in most cases.  However, if there are any commits you have on top of branches that originated from `wrye-bash/wrye-bash`, or if one of the upstream branches was force pushed to, then when you push the updated branch you will need to do it as a forced push.

| Command Line | TortoiseGit |
|--------------|-------------|
| `git checkout dev` | <ol><li>Select `TortoiseGit -> Switch/Checkout...`</li><li>Select `dev` (or `origin/dev` if you don't have a local copy yet) for `Branch`</li><li>Click `OK`</li></ol> |
| `git rebase upstream/dev` | <ol><li>Select `TortoiseGit -> Rebase...`</li><li>In the Rebase window that comes up, make sure `Upstream:` is set to `remotes/upstream/dev`.  The message in the section below should say something to the effect of `dev` will be fast forwarded to `remotes/upstream/dev`, or that nothing needs rebasing.</li><li>Click `Start Rebase`</li></ol> |
| `git push -f origin dev` | <ol><li>Select `Git Sync...`</li><li>Ensure `Remote URL:` is set to `origin`</li><li>Ensure `Force` is checked</li><li>Click `Push`</li></ol> |

#### 3. Rebase your branches
Now, you can finally rebase the branches you're working on.  You will want to rebase off whichever branch you initially branched off of (usually `dev`).  For example, if you had a branched called `issue-42`, you would first switch to the branch, then rebase, and force push to your fork.  In this case, a forced push is almost always required, because your local copy will now contain new commits from `dev`.

| Command Line | TortoiseGit |
|--------------|-------------|
| `git checkout issue-42` | <ol><li>Select `TortoiseGit -> Switch/Checkout...`</li><li>Select `issue-42` for `Branch`</li><li>Click `OK`</li></ol> |
| `git rebase origin/dev` | <ol><li>Select `TortoiseGit -> Rebase...`</li><li>Set `Upstream:` to `remotes/origin/dev`</li><li>Click `Start Rebase...`</li></ol> |
| `git push -f origin issue-42` | <ol><li>Select `Git Sync...`</li><li>Ensure `Remote URL:` is set to `origin`</li><li>Ensure `Forced` is checked</li><li>Click `Push`</li></ol> |

During the rebasing process, as always it's possible to perform an interactive rebase to clean up your branches.  On the  command line, you can do this by adding the `-i` switch.  In TortoiseGit rebasing is always interactive - just right click on the commits you want to modify, skip, or squash, and during the rebase it will pause on commits where you can edit the commit messages.

