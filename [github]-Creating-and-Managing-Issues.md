GitHub's Issue tracker is to be used for managing bug reports, feature requests,
 and general items that need to be addressed or discussed.

From a non-developer standpoint, Bug Reports or Feature Requests should be
 opened being as descriptive as possible.

As developers, you can create Issues for other people (for example, via the
 forums), but in addition you should attend to new Issues submitted if they
 haven't been addressed in a timely manner.

### Labels and Milestones

Labeling and Milestone usage is important to insure that:

1. It is clear exactly where each issue is in terms of the review process,
 work on it, etc.
2. The script for generating the second post on the Bethesda Forums will
 parse the issues based on the labels and milestones applied to each issue.

[Discussion.](https://github.com/wrye-bash/wrye-bash/issues/25)

**Note: All the labels have an explanation in the [Labels](https://github.com/wrye-bash/wrye-bash/labels)
view and on hover. Those will always be up to date, whereas this page may
lag behind!**

#### Development related labels
These are internal use labels, dealing with the organization of the repository,
 code, and other issues that don't directly affect users of Wrye Bash.
* `C-goal` - Long term goals for Wrye Bash, whether that be code related or
 otherwise.  These could be things like "refactor the patcher code", or "merge
 full Fallout 3 support".
* `C-todo` - Specific items that need to be accomplished in working towards a
 `goal`.  This could be something like "Standardize Base classes names" which
 would be work towards the goal of refactoring patchers. TODOs are not to be
 overused - they are actually subgoals and should stay rare. NB: `TODO` issues
 are `discussions` - personal TODOs better stay in the commit messages of the
 dedicated branch. Also they are not meant to be removed when the issue closes
 as the scripts on meta rely on these labels to correctly generate the changelog.
* `C-discussion` - Use (sparingly) when asking a question, looking for feedback,
 etc.

#### Bugs and Feature Requests
After reviewing a new bug report or feature request, apply the applicable labels
 to it, so the script for generating the second post can pick it up correctly.
* `C-bug` - The Issue is a bug report
* `C-enhancement` - The Issue is an Enhancement/Feature Request
* `G-oblivion`, `G-skyrim`, `G-fallout3`, `G-fallout4`, `G-falloutnv`,
 `G-morrowind` - If the Bug/Feature is only for a specific game, tag it with the
 game as applicable.  This will make the second post script only include it if
 it's applicable to the game the second post is for. If the Issue is applicable
 to all games, put no game label on it.

#### Status labels
These tag issues that are either rejected or need attention. In general when
closing an issue assign them current release milestone, unless noted otherwise.
 Apart from `review` the rest are meant to tag closed issues, except for instance
`C-regression`. 
* `C-regression` - a bug that occurred in the dev branch and hopefully fixed before
hitting master. Ideally those should not even be reported, but users do sometimes,
and sometimes it's needed (when it proves a hard nut).
* `M-need-info`: maybe valid may be not - close it. Do not assign it a milestone till
the info comes and you reopen
* `M-review` - Once an issue is ready for review - whether work on it is complete
 or it is a long standing issue (such as a goal) that has reached a point that
 extra pairs of eyes are needed. This is not meant to be left on closed issues.
* `R-invalid` - bugs reported that were the user's fault, enhancements already 
implemented etc
* `R-works-for-me` - Use this when closing a bug report that cannot be reproduced -
like invalid but may worth revisiting (to mark `invalid`).
* `R-wont-fix` - Use this when closing a bug report of a real bug, but something
 that we won't fix (usually due to technical reasons).
* `R-rejected` - Use this when closing a feature request that will not be
 implemented or for pull requests that were not merged eventually.
* `R-duplicate` - Use this when closing an Issue because there is already one open
 covering the same topic.  When closing the Issue, link to the open Issue
 that covers the same thing.
* `M-backburner` - Use when closing an issue that is not rejected but won't be
 touched in the next few releases. Do not assign a release milestone to those,
but you can assign them a generic one like 'Code Quality'

#### Tagging labels
These labels do not affect the scripts in meta in any way.
* `A-docs`  - should be used when an issue calls for some comments in the readme.
 A `doc` label may appear in a closed issue that still calls for docs. 
* `M-svn` - tags issues transfered from the svn tracker - very useful for
 classification purposes - should not be removed on closed issues.
* `A-patcher` - tags issues related to the Bash patch.
* `A-bain` - BAIN
* `A-wx` - issues with wx _and only wx_
* `A-wine` - issues related to running Bash on WINE
etc.

Note that a few labels should supersede others. As an example, say a user
 submits a bug report. A dev reviews it, tags it with `bug`.  Later he starts
 working assigning it to him/herself.  He completes the work finally, and
 tags the issue with `review`.  Someone else merges the work into `dev`,
 removes the `review` label, and closes the issue.

#### Milestone usage
Milestones will be used to track groups of Issues and work towards releases.
 For example, working towards a  305 release we should have a 305 Milestone.
 Any `bug`s and `enhancement`s that are slated for that release should be filed
 under that Milestone. If we end up releasing before all Milestone Issues are
 closed, be sure to reassign those issues to another Milestone.

### Assignee & Reviewing
Once work begins on an issue, if no assignee is set, the people working on it
 should set themselves as the Assignee. You may set yourself as Assignee prior
 to starting work if you wish. Once work is finished you can mark the issue as
 `review` so other people can review it. Current repository owners should
 periodically review the `review` issues. Some issues like bug fixes can be
 merged immediately to `dev` without needing review, others (that affect the
 code, or the repo, in more substantial ways) should be tagged `review`, be
 reviewed by the owners and merged by one of them - use common sense.
