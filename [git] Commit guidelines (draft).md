For a good summary of the whys see [this blog post](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)

Important: all commits that land to `dev` _need to compile_ at least.

For starters the commit format

```
Capitalized, short (max 72 chars) summary
<newline>
More detailed explanatory text, if necessary. Wrap it to about 72
 characters or so.
```
Hard max for git hub is 72 chars for the commit message (https://github.com/blog/926-shiny-new-commit-styles) so do not exceed this.

###Tips

- Commit often, it'll save your butt. Fire up git gui and _select lines you want in your commit_.
- Make separate small commits - this way if you want to undo something it 's super easy and
 if conflicts arise it will be much easier to resolve them.
- If you are referring to an issue from a commit do not use the issue syntax (`#<num>`) while you
 push in your private branches and rebase - use it before the final merge. Spams issues.