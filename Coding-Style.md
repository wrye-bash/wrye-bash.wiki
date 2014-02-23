This is another WIP but once we agree it will be set in stone - meaning hooks rejecting commits that do not conform - and probably remotely deleting your saved games. You've been warned.

First of all, style rules apply only to **new code**. Let's not waste time making the tens of thousands of lines of existing code a little prettier.

* Follow [PEP 8](http://legacy.python.org/dev/peps/pep-0008/).
* No trailing spaces.
* All files should end in ONE newline.
* Where possible, write code that is Python 3 compatible. I.e. if there is a way of writing something that will work only in Python 2, and another way that will work in Python 2 & 3, use the latter way.
* Don't copy/paste code. _Extract methods_.
* No silly comments - but _do comment your code_. Refer back to PEP 8 on what to comment.
* Spell check.
* Prepend unused variables with an underscore (see [here](http://stackoverflow.com/questions/5477134/how-can-i-get-around-declaring-an-unused-variable-in-a-for-loop)).
