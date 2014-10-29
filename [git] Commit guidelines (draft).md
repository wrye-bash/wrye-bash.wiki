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

Commit often, it'll save your butt. When committing fire up the git gui and select lines you want in your commit. Make separate small commits - this way if you want to undo something it is super easy and if conflicts arise it will be much easier to resolve them.