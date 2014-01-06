This is another WIP but once we agree it will be set in stone - meaning hooks rejecting commits that do not conform - and probably remotely deleting your saved games. You've been warned.

- _New code_ must be python 3 compatible. No range, print etc
- Commits must be at most 80 lines wide. NO EXCEPTIONS.
- No trailing space, no extra blank lines.
- All files should end in ONE newline.
- NO COPY PASTE. I recently saw a patch made by `copyPaste()` - as if the situation was not awful already. _Extract methods_
- No silly comments - but _do comment your code_. Especially your fields, methods and the like. Follow python underscore convention for "private" methods.
- Spell check.
- Avoid reserved names. Bash has a big problem with this - if one of those leads to a bug it will never be found. Don't call your variable file - call it file_
- Prepend unused variables with an underscore (? http://stackoverflow.com/questions/5477134/how-can-i-get-around-declaring-an-unused-variable-in-a-for-loop)
