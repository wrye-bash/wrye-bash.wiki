__tl;dr__

```
# when ready to merge
git checkout dev
git pull # take in upstream changes
git checkout yourbranch
git rebase dev # ALWAYS, you may run to conflicts (you would not avoid anyway on merge)
git checkout dev
git merge yourbranch [--no-ff] # use --no-ff when you want to preserve the branch - not for
# trivial branches with a couple of commits
```
__Longer version__:

The standard procedure for contributing to the repo is branching off `dev`

		git checkout dev # local branch set up to track remotes/origin/dev
		git checkout -b devname-branchname

In what follows `devname` stands for your devname-* branches but also for fix-* or feature-* branches you're working on _alone_. __Never rebase branches you've pushed and other people have used.__

Get in the habit of rebasing your branches over `dev` frequently. This way you take latest fixes/features in, plus, in case conflicts arise<sup>1</sup>, you spot them early when they can be resolved more easily.

___Wrong :___

- Upstream

		dev A - B - C - E	# E is a new commit added since you branched off

- Locally (`git checkout dev`):

		dev* A - B  - C
				       \
		devname         D

- Merge (`git merge devname --no-ff`):

		dev* A - B - C - D'	# D' is your merge commit - due to --no-ff in this case
					  \ /
		devname        D

- Pull `development` _that is fetch and merge_ (`git pull`):

		dev* A -  B - C - D' - E'	 # E' is the merge commit of your local dev branch and upstream one !
				      \ /
		devname        D
		
So that's a mess.

___Correct way :___

	$ git pull # be sure to pull dev also
	$ git checkout devname
	$ git rebase dev

After those you have

	A - B - C - E
		         \
		          D'	# notice the ' - it is not the D commit anymore, but has the same changes


your branch is "rebased"<sup>2</sup> on the HEAD of `dev` - hence this command's name.

Then merge devname to dev (if passed review) and push ` A B C E D'` if `D'` is a single (couple small) commits or merge `--no-ff` if `D'` is a series of commits you want to preserve history of - in this case you'll end up with:

		dev* A -  B - C - E - D''	 # D'' being the no-ff merge
				           \ /
		devname             D'


<sup>1</sup>: mostly due to working on the same code area one of the recent `dev` commits touched, we should avoid this.

<sup>2</sup>: this is the point when conflicts may arise - good luck.