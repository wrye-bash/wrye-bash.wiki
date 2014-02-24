This page is for summarising how this repository is to be used by developers. Feel free to discuss amendments in its related [issue](https://github.com/Wrye-Bashers/wrye_bash_refactoring/issues/21).

### Branches

Developers should make a new branch for any new work they do - don't just start committing into an existing branch. 

This repository categorises branches according to their name (broadly following the workflow described [here](http://nvie.com/posts/a-successful-git-branching-model/)):

* `master`: This is the stable branch. At all times, the content of this branch must be ready for immediate release (including release metadata). Ideally this would consist of commits with subject just the release name and message the changelog for this release. We can merge in master from `fix-*`  and `rel-*` branches - merging from a `fix-` means that this is a minor release at least.
* `develop`: This is the main development branch. All individual contributions get merged here. When development reaches a stage where the developers wish to make a release, it gets branched off to a `rel-*` branch. Only stable changes should be in here.
* `rel-*`: These are transitory branches for making release-specific changes (eg. updating version numbering). When the required changes are done, they can be merged into `master`. Up to one release branch should exist at any one time (if you're not in the process of putting together a release, there should be no release branch).
* `fix-*`: These are transitory branches for making hotfixes to critical issues discovered in releases. When the hotfix has been finished, they are merged into the `release-*` branch if it exists, or `master` if there is no release branch.
* `feature-*`: These are transitory branches for working on specific features. They may be branched off `develop` or other `feature-*` branches.
* `devname-*`: These are "private" transitory branches, which should start with the name of the developer who "owns" it, preferably in lowercase, eg. `wrinklyninja-fallout-support`. Developers can do whatever they want with their branches, and nobody should base branches off or commit to another developer's personal branches.  We push them to this repository simply so that we can see what each other are up to - one can branch off locally to use the commits in the branch. It is possible however to merge one of these branches to develop- related (but not release related) branches. In such cases the merge should be `--no-ff` and the branch should afterwards be deleted (as usual).

Transitory branches can be deleted once they have been merged into `develop` or `master` which are the only permanent ones. Merging should also be used for anything other than personal branches, where developers can rebase if they wish (except as noted). Merging with `--no-ff` is the preferec way as it keeps the branch history while allows us to delete the branch.

If two developers want to team up to work on something that one of the developers has been doing in a personal branch, then a feature branch should be branched off the personal branch, and then the personal branch deleted. This prevents future rebases in the personal branch from breaking the feature branch history. Alternatively, a new branch could be formed off `develop` and diffs from the personal branch applied as necessary. There are probably a bunch of other ways too. The important thing is to remove the possibility of personal branch history changes messing with the feature branch.

When merging, be sure to use the `--no-ff` option, as this makes it [easier to see](https://stackoverflow.com/questions/9069061/what-is-the-difference-between-git-merge-and-git-merge-no-ff) where branches were merged in the history.