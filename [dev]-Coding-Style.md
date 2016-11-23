This is another WIP but once we agree it will be set in stone - meaning hooks
 rejecting commits that do not conform - and probably remotely deleting your
 saved games. You've been warned.

* Follow [PEP 8](http://legacy.python.org/dev/peps/pep-0008/),
 readability counts.
* Wrap your code: new code should conform to the PEP8 79 characters
 rule - [discussion](https://github.com/wrye-bash/wrye-bash/issues/74).
* Whitespace: do not follow PEP8 two newlines between classes guideline - _one_ newline
 (existing convention + we really can't make the files even bigger). 
 _Do follow PEP8_ on the rest on newlines (including avoiding them as hell). 
 If you miss blank lines time to consider helper methods. All files should end in 
 **one** newline
 ([see also](https://stackoverflow.com/questions/729692/why-should-files-end-with-a-newline)).
 No trailing spaces.
* Don't copy/paste code. _Extract methods_.
* _Do comment your code_. Refer back to PEP 8 on what to comment.
* Spell check.
* Prepend unused variables with an underscore (see
 [here](http://stackoverflow.com/questions/5477134/how-can-i-get-around-declaring-an-unused-variable-in-a-for-loop)).
* _Append_ an underscore to built in symbols that you use as names of local
 variables. Do not name your variable `file`. Name it ~~`file_`~~ - actually name it somethig
unique and descriptive as target_ini_file - go ahead and rename variables with appended underscores.
* `_` in general is reserved for the translation function or an undefined
 variable as python sometimes uses it in iterations.
* Where possible, write Python 3 compatible code. Ask a developer if unsure, as
 [`six.py`](https://pypi.python.org/pypi/six) might be an option we might consider.
* All Python files shebangs should be universally portable.
 Use this: `#!/usr/bin/env python`.
* Prefer single quotes for strings, except when the string contains single quotes.

Note on `globals()` and co: _forbidden_. Used in places in the code (most
 notably in the patcher dialog and in setting the game) but this is not to be imitated
and actually those uses must be revisited.

Variable naming: do _not_ name your local variable (or even worse a class attribute)
_data, items_ or for heaven's sake _list_. If in doubt do a search - if your newly
named variable has some 100 occurrences you are doing it wrong. There are a couple
thousand occurrences of the word _data_ and half a thousand _items_ in the code. Always
choose a descriptive name for your variable/attribute (data ? items ?) and never a
widely used python builtin/method.

#####Underscores:

Use them ! It is very useful in 100k lines of code to specify what class method/attributes 
are supposed to be used by clients and what is an implementation detail. 
Plus sorts well in
the debugger. Unfortunately Bash was not written with encapsulation in mind - new code
however is. In general:

- Leading underscores in methods and attributes: mark internal class API, wx plumbing
etc - good code health. Keep in mind that _internal API_ is in the making.
- Trailing underscores: signal shadowing - bad code health.
- Leading underscores in _method parameters_: monkey patches, WIP APIs etc - _very_ bad code health.
Except if the method parameter is indeed only used inside the class, which may be good.

#####Forbidden variable/attributes names

Builtins - like `file, dir, type` - and (expect the list to grow)

    data item(s) selected refresh attr(s) mtime size path name choice(s) text help ini archive(s)


#####Exceptions

Do _not_ base your control flow on exceptions. [Google c++ style guide](https://google.github.io/styleguide/cppguide.html#Exceptions) forbids exceptions - in python we can't quite, but certainly avoid them in your
methods. Exception throwing methods are difficult to reason about - unfortunately,
unlike Java's, python's exceptions are not required to be caught or declared in the method signature leading to even more
confusion - as a lot of methods (including some std ones) throw undocumented exceptions.
Plus Bash exceptions were well defined in the beginning to get blurred up later (like the rest of the code).
We need an exception module but that's later.

#####General:

- Patches with a negative line count will be preferred. _Less code
more features_ is a great motto.
- Code wrapping at 79 chars (and line count) is a measurable code metric - a space after a
comma is not. Prefer omitting the space than splitting the line.
- One line of code [equals](https://youtu.be/OSGv2VnC0go?t=45m58s) one sentence in English

