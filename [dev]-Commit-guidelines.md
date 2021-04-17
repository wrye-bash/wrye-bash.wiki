For a good summary of the whys see [this blog post](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)

Important: commits on `dev` where WB does not launch are **strictly verboten**.
In fact, the guideline for dev is that WB should launch and that all menus
should work.

For starters the commit format:

```
Capitalized, short (max 72 chars, see below) title
<newline>
More detailed explanatory text, if necessary (it usually is).
Try to keep it wrapped at 72 characters.
```

Hard max for the commit title for GitHub is 72 chars (https://github.com/blog/926-shiny-new-commit-styles) so do not exceed this.
In fact, try to keep it to ~50 chars if possible.

If your commit has a message body terminate the title in `:` - looks better.

Commits should be **self contained**, that is they must not break _any_ existing functionality and be focused -
doing one thing, clearly documented in the commit message and with the least number of changes. Do _not_ include formatting
changes in your commit. The reviewer needs to spend time to check every line in there and the realization that _hey those_
_lines just differ in formatting_ will make them very impatient with your patch.

### Tips

- Commit often, it'll save your butt. Fire up `git gui` and _select lines you want in your commit_.
- Make separate small commits - this way if you want to undo something it 's super easy and if
  conflicts arise it will be much easier to resolve them.
- If you are referring to an issue from a commit do not use the issue syntax (`#<num>`) while you
  push in your private branches and rebase. Instead, put a space after the hash (`# <num>`) and
  change it right before the final push.
- Rebase on dev as soon as there are changes. Rebase on dev as soon as there are changes.
  Rebase on dev...