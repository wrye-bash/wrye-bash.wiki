This page is for summarizing how this repository is to be used by developers and presenting its branching model. [Discussion](https://github.com/Wrye-Bashers/wrye_bash_refactoring/issues/21).

### Branches

Developers should make a new branch for any new work they do off the `dev` branch. Don't just start committing into an existing branch. Branching off and merging back to `dev` are discussed in the [wiki](/wrye-bash/wrye-bash/wiki/%5Bgithub%5D-Contributing:-branching-and-merging-to-dev-using-rebase)

The branching model, broadly following the workflow described [here](http://nvie.com/posts/a-successful-git-branching-model/), is:

* `master`: This is the stable branch. At all times, the HEAD of this branch is the last stable release (including release metadata), or release to be. The commit's subject should be the release number (ex 304.4) and its message the changelog for this release. We can merge in master from `rel-*` branches.
* `dev`: This is the main development branch. All individual contributions get merged here. When development reaches a stage where the developers wish to make a release, it gets branched off to a `rel-*` branch. Only stable changes should be in here.
* `rel-*`: These are transitory branches for making release-specific changes (eg. updating version numbering). When the required changes are done, they can be merged into `master`. Up to one release branch should exist at any one time (if you're not in the process of putting together a release, there should be no release branch).
* `fix-*`: These are transitory branches for making hotfixes to critical issues discovered in releases. When the hotfix has been finished, they are merged into the `release-*` branch if it exists, or `dev` if there is no release branch.
* `feature-*`: These are transitory branches for working on specific features. They may be branched off `dev` or other `feature-*` branches.
* `devname-*`: These are "private" transitory branches, which should start with the name of the developer who "owns" it _in lowercase_, eg. `wrinklyninja-fallout-support`. Developers can do whatever they want with their branches, and nobody should commit to another developer's personal branches or base branches off them as `devname-*` branches may have their history rewritten or altogether deleted at devname's discretion.  We push them to this repository simply so that we can see what each other are up to. It is possible however to merge one of these branches to develop related (but not release related) branches. In such cases the merge should be `--no-ff` and the branch should afterwards be deleted (as usual).

Transitory branches can be deleted once they have been merged into `dev` or `master` which are the only permanent ones. Merging should also be used for anything other than personal branches, where developers can rebase if they wish (except as noted). Merging with `--no-ff` is the preferred way as it keeps the branch history while allowing us to delete the branch.

If two developers want to team up to work on something that one of the developers has been doing in a personal branch, then a feature branch should be branched off the personal branch, and then the personal branch deleted. This prevents future rebases in the personal branch from breaking the feature branch history. Alternatively, a new branch could be formed off `dev` and diffs from the personal branch applied as necessary. There are probably a bunch of other ways too. The important thing is to remove the possibility of personal branch history changes messing with the feature branch.

When merging, be sure to use the `--no-ff` option, as this makes it [easier to see](https://stackoverflow.com/questions/9069061/what-is-the-difference-between-git-merge-and-git-merge-no-ff) where branches were merged in the history.

In short

| Branch        | Rewrite history| Branch off allowed<sup>1</sup> |Merged into   | Forked from |
| :-------------|:--------------:| :-----------------------------:| :--------:| :----------:|
| dev           | No             | Yes                            | No        | master      |
| master      | No  |   No | No | [svn 3177](https://github.com/wrye-bash/wrye-bash/tree/SVN-3177-dev-fork)
| rel-* | No  |    No | master | dev
| fix-* | Depends<sup>2</sup>  |    No | dev or rel-* | dev
| feature-* | Depends<sup>2</sup>  |    No | dev or rel-* | dev
| devname-* | Yes  |    No | dev | any

<sup>1</sup>: of course you can and should branch off from wherever you want locally and even publish those local branches as `devname-*` ones.

<sup>2</sup>: Yes if someone is assigned the related issue, works alone and has said so in the issue comments - if many people are working on the same fix/feature then No.
