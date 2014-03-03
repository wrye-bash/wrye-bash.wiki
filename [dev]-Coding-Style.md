This is another WIP but once we agree it will be set in stone - meaning hooks rejecting commits that do not conform - and probably remotely deleting your saved games. You've been warned.

First of all, style rules apply only to **new code**. Let's not waste time making the tens of thousands of lines of existing code a little prettier.

* Zen: Readability counts. >>> import this
* Follow [PEP 8](http://legacy.python.org/dev/peps/pep-0008/).
* Amount of chars on lines don't have to adhere to the PEP8 79 characters rule, but please be reasonable with the amount of chars that can comfortably fit on the screen with today's desktop hardware (Ex: 100-120 characters). **Never** under any circumstances should any line ever exceed 999 characters (Ex: 1024). This is a general cross platform thing and wreaks havoc with unworthy text editors and runnability). So for example, if you have a really long tuple, be reasonable about the amount of lines it takes up.
* There are some instances where aligning code to match up improves readability vastly, though it is frowned upon in general. Use good judgement here.
* Do not follow PEP8 2 newlines between classes - _one_ newline (existing convention + we really can't make the files even bigger). _Do follow PEP8_ on the rest on newlines (including avoiding them as hell). If you miss new lines consider helper methods.
* All files should end in **one** newline ([see also](https://stackoverflow.com/questions/729692/why-should-files-end-with-a-newline)).
* No trailing spaces.
* All Python files shebangs should be universally portable. Use this: `#!/usr/bin/env python` Zen: There should be one-- and preferably only one --obvious way to do it.
* Where possible, write code that is Python 3 compatible. I.e. if there is a way of writing something that will work only in Python 2, and another way that will work in Python 2 & 3, use the latter way. Ask a developer if unsure, as `six.py` might be an option we might consider.
* Don't copy/paste code. _Extract methods_.
* No silly comments - but _do comment your code_. Refer back to PEP 8 on what to comment.
* Spell check.
* Prepend unused variables with an underscore (see [here](http://stackoverflow.com/questions/5477134/how-can-i-get-around-declaring-an-unused-variable-in-a-for-loop)).
* Append an underscore to built in symbols that you use as names of local variables. Do not name your variable `file`. Name it `file_`.
* Do not use standard keyword/library/method names as variable names. id=id, file=file, etc=etc is a no-no. Ex: Use something such as id=ID_ISNOWMOREDESCRIPTIVE. Ex: fileIsOpen = open('file.txt', 'r'); fileIsOpen.close()
* `_` in general is reserved for the translation function or an undefined variable as python sometimes uses it in iterations.
