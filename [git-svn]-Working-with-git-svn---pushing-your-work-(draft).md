First a heads up.

You should **Never, Ever push in the master branch. NEVER**. Umm, _never_.

So you have to create your branch and push this. Your branch is your branch, you may delete it, rewrite history, merge commits, split commits _(the more the merrier)_ - the later three with `rebase -i`, which is a console thing and not a GUI one unfortunately. All this is not good practice for "production", but we are trying to get the hang of it.

So you can create a new branch via the console:

    $ git checkout -b utumno_refactoring_helpers_UNTESTED

The bad thing with this is you do not have a clear idea of where exactly the branch is in the tree. Enter gitk (comes with git):

![add branch in gitk](images/gitk_adding_branch.bmp)

Give it a [nice name](http://youtu.be/4XpnKHJAok8?t=41m27s), check it out (right click on the branch name > checkout this branch) and start committing