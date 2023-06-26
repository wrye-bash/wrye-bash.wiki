This is a short and quick guide to building Wrye Bash from source. The process has been modified to make it as easy and painless as possible.

*If you are looking to make a full release, see [[github] Making A Release](/wrye-bash/wrye-bash/wiki/%5Bgithub%5D-Making-A-Release).*

## Requirements

There is only one hard requirement - [Python 3.11 64bit](https://www.python.org) (it *really* must be 64bit). To download the source repository either download the [archived repository](https://github.com/wrye-bash/wrye-bash/archive/nightly.zip) or use [Git](https://git-scm.com/download/win) - `git clone https://github.com/wrye-bash/wrye-bash.git`.

Once you have these two things, [open a terminal in the `wrye-bash` folder](https://superuser.com/questions/339997/how-to-open-a-terminal-quickly-from-a-file-explorer-at-a-folder-in-windows-7).

## Building

Enter the following commands on the terminal, substituting `path/to/python.exe` with the path to your `python.exe` (default is `C:\Users\User\AppData\Local\Programs\Python\Python311\python.exe` but prefer to create a dedicated virtual environment):

```batch
path/to/python.exe -m pip install -r requirements.txt
path/to/python.exe scripts\build.py
```

The three built distributables will be under `scripts\dist`.

* To create a commit with the change, add the `--commit` parameter.
* To build a stable release instead of a nightly, add the `--production` parameter.
* To update the taglists before building, add the `--update-taglists` parameter.