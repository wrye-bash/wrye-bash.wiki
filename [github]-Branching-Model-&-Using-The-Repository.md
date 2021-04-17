This page is for summarizing how this repository is to be used by developers and presenting its branching model. 
It is intended for people who have write rights in the repository, or contributors and testers who need to grok
what's going on where. If you want to contribute set up a fork and follow a similar scheme in your fork. When ready
do not issue a pull request - contact instead a member of the team in the relevant issue and let
them review. Then those branches can be pulled from the fork and integrated with upstream.

### Branches

Developers should make a new branch off the `dev` branch for any work they do. Don't just start committing into an existing branch. Branching off and merging back to `dev` are discussed in the [wiki](https://github.com/wrye-bash/wrye-bash/wiki/%5Bgithub%5D-Branching-and-merging-to-dev-using-rebase)

Only the releasers team should ever merge to `dev` and `master` branches.

The branching model, broadly following the workflow described [here](http://nvie.com/posts/a-successful-git-branching-model/), is:

* `master`: This is the releases branch. At all times, the HEAD of this branch is the last stable release (including
release metadata). The commit's subject should read 'Merge branch 'rel-###' into master:' and its message provide a general overview of this release. We can merge in master from `rel-*` branches.
* `dev`: This is the main development branch. All individual contributions get merged here. When development reaches a stage where the developers wish to make a release, it gets branched off to a `rel-*` branch. Only stable changes should be in here, and every commit should build fine.
* `nightly`: This is what we build nightly/WIP builds from. Commits land here for testing.
* `rel-*`: These are transitory branches for making release-specific changes (eg. updating readme's etc). When the required changes are done, they can be merged into `master`. Up to one release branch should exist at any one time (if you're not in the process of putting together a release, there should be no release branch).
* `devname-*`: These are "private" transitory branches, which should start with the name of the developer who "owns" it _in lowercase_, eg. `wrinklyninja-fallout-support`. Developers can do whatever they want with their branches, and nobody should commit to another developer's personal branches as `devname-*` branches may have their history rewritten or altogether deleted at devname's discretion.  We push them to this repository simply so that we can see what each other are up to. It is possible however to merge one of these branches to develop related (but not release related) branches. Inparticular
  * [utumno-wip](https://github.com/wrye-bash/wrye-bash/tree/utumno-wip): bleeding edge dev branch. Do have a look if interested in contributing or testing very latest features/fixes.
* `issue-*`: Those are semi-transitory branches (issue stands for the issue number, ex `200-argparse`), where two developers can work 
together. An example would be an owner cherry picking commits from a fork addressing a particular issue - both to
make them more visible and easier to merge on `dev`. The fork owner may then pull this branch and continue working
from there. Those branches histories' are at the discretion of their owners (in practice they're there to be
rebased ;)).


Transitory branches can be deleted once they have been merged into `dev` or `master` which are the only permanent ones. Merging with [`--no-ff`](https://stackoverflow.com/questions/9069061/what-is-the-difference-between-git-merge-and-git-merge-no-ff) is the preferred way as it keeps the branch history while allowing us to delete the branch. _However_ when the branch you merge consists of one commit (or a couple) do __not__ use the `--no-ff` flag as it adds unnecessary complexity. Also whenever merging on `dev` (ff or not) ___always rebase on dev___ before merging
as it makes the tree much more linear (see the relevant [wiki article](https://github.com/wrye-bash/wrye-bash/wiki/%5Bgithub%5D-Branching-and-merging-to-dev-using-rebase))

If two developers want to team up to work on something that one of the developers has been doing in a personal
branch (or a fork), then an `###-*` issue branch should be branched off the personal branch, and then the personal branch
deleted. Alternatively, a new branch could be formed off `dev` and commits from the personal branch cherry-picked
as necessary. There are probably a bunch of other ways too.

In short

| Branch        | Rewrite history| Branch off permanent<sup>1</sup> |Merged into   | Forked from |
| :-------------|:--------------:| :-----------------------------:| :--------:| :----------:|
| dev           | No             | rel-| never | master      |
| master      | No  |   No | never | [svn 3177](https://github.com/wrye-bash/wrye-bash/tree/SVN-3177-dev-fork) |
| rel-* | No  |    No | master and dev | dev |
| issue-* | Depends<sup>2</sup>  |    No | dev or rel-* | dev or rel-* |
| devname-* | Yes  |    No | dev | any |

<sup>1</sup>: of course you can and should branch off from wherever you want locally and even publish those local branches as `devname-*` ones.

<sup>2</sup>: Yes if someone is assigned the related issue, works alone and has said so in the issue comments - if many people are working on the same fix/feature then No.

[Discussion](https://github.com/Wrye-Bashers/wrye_bash_refactoring/issues/21). 
