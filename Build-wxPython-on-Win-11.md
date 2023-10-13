This journey sparked from a desire to patch the type-stub generating code in wxPython (lojack). Turns out, there are a lot of unwritten prerequisites and some issues in the wxPython code that have to be corrected. Here's a short summary:

- Invalid escape sequences in strings
- Incorrect passing of environment variables in the build scripts
- Missing dependencies in the build instructions
- Missing files in the repository needed for a documentation build.

A lot of this is based on [Compile wxPython 4.1.2a1 using Microsoft C++ Build Tools 2019 ](https://gist.github.com/oleksis/8637f096b97e18e00786e46465e97b34), but I had to dig into things and correct a few other issues.

All commands are entered via Powershell, unless otherwise noted.

# Install the MSVC compiler
Using the [Visual Studio Installer](https://visualstudio.microsoft.com/downloads/) (Community) I selected the following workloads:
- Python Development
- Desktop development with C++

# Setup your environment
> NOTE: I'm building this on Python 3.12

### Grab the source code:
```
> git clone https://github.com/wxWidgets/Phoenix.git
> cd Phoenix
> git submodule update --init --recursive
```
> NOTE: For some reason, even starting from here I run into `distutils.errors.DistutilsFileError: can't copy 'sip\siplib\LICENSE': doesn't exist or not a regular file` when building (although the `dox` and `etg` commands work fine).  If you start by grabbing the release tarball, this missing file seems to be included.

### Setup a virtual environment
```
> py -m venv .venv --prompt=wxPython --upgrade-deps
> .venv/Scripts/Activate.ps1
(wxPython)> pip install -r ./requirements.txt
```

### Setup WSL2
We'll setup WSL, I just used the default Linux distro (Ubuntu) and it worked fine. However, it seems WSL2 has DNS issues, so I had to edit a few config files to get the internet working (needed for installing doxygen and graphviz).

Even though I've seen points on the internet saying WSL2 does not require Hyper-V, I did have to install these (requires 2 restarts)
- In BIOS, ensure virtualization is enabled. This needs to be done before installing Hyper-V components, or it won't let you install all of them.
- In the Control Panel, choose Programs and Features -> Turn Windows Features on or off.  Then select to install all of the Hyper-V components.

Install Ubuntu:
`> wsl --install`
Setup the root user however you want. If it doesn't launch into WSL automatically (it didn't for me, but I had to go through and install the Hyper-V stuff as an interlude): `> wsl` logs into the distro.

Next, my WSL install had DNS issues (possibly due to having a VPN installed). So I had to edit a few config files to manually set the DNS address:
- Edit `/etc/wsl.conf` (I used nano for this, you can use whatever editor you want) 
```
lojack@****:/mnt/c/Users/****$ sudo nano /etc/wsl.conf
```
Add the lines
```
[network]
generateResolvConf = false
```
- Edit `/etc/resolv.conf`:
```
lojack@****:/mnt/c/Users/****$ sudo nano /etc/resolv.conf
```
Change the line `nameserver #.#.#.#` to a valid nameserver address.  You can just use whatever your current DNS server your computer is using, or some known public one (like `8.8.8.8`) or whatever.
- Change permissions on `/etc/resolve.conf`:
```
lojack@****:/mnt/c/Users/****$ sudo chattr +i /etc/resolv.conf
```

Restart the WSL distro: (in Powershell):
```
> wsl --shutdown
> wsl
lojack@****:/mnt/c/Users/****$ exit
```

Update and install required packages:
```
lojack@****:/mnt/c/Users/****$ sudo apt update && sudo apt upgrade
lojack@****:/mnt/c/Users/****$ sudo apt install doxygen
lojack@****:/mnt/c/Users/****$ sudo apt install graphviz
```
Doxygen is vital for parsing the CPP code and pulling out relevant data for generating both documentation, but also the python type-stub files.
Graphviz is used to generate the inheritance tree diagrams in the documentation.

# Apply patches
A few edits need to be made to the wxPython source.

In build.py:
@@ -1,4 +1,3 @@
```diff
-#!/usr/bin/python
 #----------------------------------------------------------------------
 # Name:        build.py
 # Purpose:     Master build controller script.
@@ -970,7 +969,7 @@ def _doDox(arg):
         os.environ['WX_SKIP_DOXYGEN_VERSION_CHECK'] = '1'
 
         d = posixjoin(wxDir(), 'docs/doxygen')
-        d = d.replace('\\', '/')
+        d = dos2bashPath(d)
         cmd = '"{}" -l -c "cd {} && ./regen.sh {}"'.format(bash, d, arg)
     else:
         os.environ['DOXYGEN'] = doxCmd
```
- I removed the shebang, because it interferes with the venv I set up, and runs the wrong installation of python.
- We need to convert `d` into a WSL path here, otherwise it'll use the Windows version of the path and fail with a "file not found".  Since we installed doxygen ourselves, we have the version required by the wxWidgets build script (wxPython and wxWidgets are out of sync here). If you get a doxygen error mismatch, you can override the version check by *correctly* passing the `WX_SKIP_DOXYGEN_VERSION_CHECK` variable, by changing:
```python
cmd = '"{}" -l -c "cd {} && WX_SKIP_DOXYGEN_VERSION_CHECK=1 && ./regen.sh {}"'.format(bash, d, arg)
```

In sphinxtools/constants.py:
```diff
--- a/sphinxtools/constants.py
+++ b/sphinxtools/constants.py
@@ -223,7 +223,7 @@ class Enumeration(object):
         return self.reverseLookup[value]
 
 
-CONSTANT_RE = re.compile('^([\w\s,]+)=', re.M)
+CONSTANT_RE = re.compile(r'^([\w\s,]+)=', re.M)
 
 EXCLUDED_ATTRS = ['__builtins__', '__doc__', '__name__', '__file__', '__path__',
                   '__module__', '__all__', '__cached__', '__loader__', '__package__',
```
That regex string needs to be a raw string for the escapes to be read properly.  Moreover, on Python 3.12 `\w` in a non-raw string is now a SyntaxError instead of SyntaxWarning.

# Run build scripts
You should run
```
(wxPython)> py build.py build
```
At least once, it will generate a few needed files for other options.

Some other useful build commands:
- `dox` - runs doxygen to pull data from the CPP files for use with SIP (the wrapper code).
- `etg` - runs the ETG generation tools - generates SIP wrappers, generates python stub files, etc.
- `clean` - removes all generated files
- `touch` - Marks dox generated files as new, so when etg runs it reprocesses them (useful when making changes to the etg code, but not the underlying wxPython source files).

For example, when messing with the pyi generation script, I commonly run
```
(wxPython)> py build.py touch etg
```
