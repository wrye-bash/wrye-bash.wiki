GitHub's Issue tracker is to be used for managing bug reports, feature requests, and general items that need to be addressed or discussed.

From a non-developer standpoint, Bug Reports or Feature Requests should be opened being as descriptive as possible.

As developers, you can create Issues for other people (for example, via the forums), but in addition you should attend to new Issues submitted if they haven't been addressed in a timely manner.

Labeling and Milestone usage is important to insure that:
1. It is clear exactly where each issue is in terms of the review process, work on it, etc.
2. The script for generating the second post on the Bethesda Forums will parse the issues based on the labels and milestones applied to each issue.

### Development related labels
These are internal use labels, dealing with the organization of the repository, code, and other issues that don't directly affect users of Wrye Bash.
* `git` - Discussion related directly to the use of git, GitHub, repository layout, etc.
* `goal` - Long term goals for Wrye Bash, whether that be code related or otherwise.  These could be things like "refactor the patcher code", or "merge full Fallout 3 support".
* `TODO` - Specific items that need to be accomplished in working towards a `goal`.  This could be something like "standardize the `writeToFile` function", which would be work towards the goal of refactoring patchers.
* `discussion` - Use then when asking a question, looking for feedback, etc.

### Bugs and Feature Requests
After reviewing a new bug report or feature request, apply the applicable labels to it, so the script for generating the second post can pick it up correctly.
* `bug` - The Issue is a bug report
* `enhancement` - The Issue is an Enhancement/Feature Request
* `oblivion`, `skyrim`, `fallout`, `fnv` - If the Bug/Feature is only for a specific game, tag it with the games as applicable.  This will make the second post script only include it if it's applicable to the game that the second post is for.  If the Issue is applicable to all games, put no game label on it.
* `accepted` - Use this label for a bug that is verified as a bug, or a feature that we have agreed to implement.
* `in progress` - Use this once work on an Issue begins.  This label supersedes `accepted`.
* `ready` - Once work is complete on an issue, but has not yet been merged into the `develop` branch.  Supersedes `in progress`.  After the work has been merged into `develop`, this label should be removed.
* `not a bug` - Use this when closing a bug report if it turns out the mentioned but is in fact, not a bug.  It's OK to remove the `bug` label in this case as well.
* `wont fix` - Use this when closing a bug report of a real bug, but something that we won't fix (usually due to technical reasons).
* `works for me` - Use this when closing a bug report that cannot be reproduced.
* `rejected` - Use this when closing a feature request that will not be implemented.
* `duplicate` - Use this when closing an Issue because there is already one open covering the same topic.  When closing the Issue, try to link to the open Issue that covers the same thing.

Note that a few labels should supersede others.  As an example, say a user submits a bug report.  A dev reviews it, tags it with `accepted` and `bug`.  Later he starts working on it, removes `accepted` and replaces it with `in progress`.  He completes the work finally, and replaces `in progress` with `ready`.  Someone else merges the work into `develop`, removes the `ready` label, and closes the issue.

Essentially, the only labels that should be left on closed issues are:
* `bug`, `enhancement`, `not a bug`, or `duplicate`.
* `oblivion`, `skyrim`, `fallout`, `fnv` as applicable.
* `wont fix`, `works for me`, `rejected` for bugs or enhancements that will not be fixed or implemented.

### Assigning Assignees
Once work begins on an issue, if no assignee is set, the people working on it should set themselves as the Assignee(s).  You may set yourself as Assignee prior to starting work if you wish.

### Milestone usage
Milestones will be used to track groups of Issues and work towards releases.  For example, working towards a  305 release we should have a 305 Milestone.  Any `bug`s and `enhancement`s that are slated for that release should be filed under that Milestone.  If we end up releasing before all Milestone Issues are closed, be sure to reassign those issues to another Milestone.