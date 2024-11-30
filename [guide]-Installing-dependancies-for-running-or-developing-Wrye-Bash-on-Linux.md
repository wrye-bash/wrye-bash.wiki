So disclaimer first: I'm a total Linux newbie approaching this, some of the steps here are probably obvious, easy to someone that is used to working in the Linux ecosystem, or even not the best way to do it. Also, things change all the time, so I wouldn't use this as a step-by-step guide, but rather a central place that can lead you to more up to date information.

Background: I have Pop OS (a Ubuntu based distro) on my laptop, and wanted to do some development while I was out of the house.
The problems:
- The Python 3 installation was Python 3.10.  A lot of the OS internals rely on the fact that it's Python 3.10 and not something else, so it's not as simple as just upgrading this to the Python version I wanted to use.  Wrye Bash (at the time of writing) runs on Python 3.12, I wanted to develop on Python 3.13.
- Some python packages have binary portions (notably: wxPython) that need to be built from source in order to install. You have to make sure any dependencies to the build process are present in order for this to succeed.

## Setting up Python 3.13
From my brief research, it looks like [pyenv](https://github.com/pyenv/pyenv) is the most common tool to use to manage multiple Python installations, without messing up the system Python installation.

### Install pyenv
Check the pyenv page for the must up to date installation and configuration steps, but the gist of it is:
- 1) Installing: `curl https://pyenv.run | bash`
- 2) Configuring in bash: editing `~./.bashrc`, `~/.profile`, etc.

### Install build dependencies for Python
Again, check the pyenv page for most up to date instruction (and exact package names needed for your Linux distro). For me (Ubuntu) it was:
```bash
sudo apt update
sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev curl git libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-def liblxma-dev
```

### Build/Install Python
This should be as simple as
`pyenv install 3.13`
But, if you want some configuration options, read through the pyenv page and linked resources there. For example, I followed the extra steps for higher optimizations in Python (up to ~30% improvement in speed, depending on workloads) found [here](https://github.com/pyenv/pyenv/blob/master/plugins/python-build/README.md#building-for-maximum-performance):
```bash
env PYTHON_CONFIGURE_OPTS='--enable-optimizations --with-lto' PYTHON_CFLAGS='-march=native -mtune=native' pyenv install --verbose 3.13
```
The verbose flag here helps diagnose any issues during the build process.

## Preparing your Python environment
Now that we have a copy of the Python version we want, we can install the python dependencies for Wrye Bash. I prefer working in a python virtual environment, but you can skip those steps if you want. First navigate to where you have your local copy of Wrye Bash, then:

Set this directory and sub-directories to use the Python version you want:
`pyenv local 3.13`
This just makes a `.python_version` file in the directory, which is how pyenv knows what version of python to invoke when you execute `python <command>` or `pip <command>`.

Set up a virtual environment:
`python -m venv .venv --prompt=WryeBash`

Activate the virtual environment:
`source .venv/bin/activate`

### Install wxPython build dependencies
This is probably the step that will differ the most depending on what Linux distro you have. We need to grab the various binary and source dependencies that wxPython need to build. Read the blog post [here](https://wxpython.org/blog/2017-08-17-builds-for-linux-with-pip/index.html) for why wxPython is distributed this way, but check the github readme [here](https://github.com/wxWidgets/Phoenix?tab=readme-ov-file#prerequisites) for the most up to date list of dependencies needed. The instructions there are written for Ubuntu, so if you're on a different system you might have to use some Linux experience to translate that list to your specific setup. For example packages that end in `-dev` might end in `-devel` for you. This might not be the best way, but I found using grep to be helpful when tracking down packages, for example `apt list | grep "gtk"`.

In the end, these are the packages I need for wxPython on my system:
```
sudo apt install dpkg-dev build-essential python3-dev freeglut3-dev libgl1-mesa-dev libglu1-mesa-dev libgstreamer-plugins-base1.0-dev libgtk-3-dev libjpeg-dev libnotify-dev libpng-dev libsdl2-dev libsm-dev libtiff-dev libwebkit2gtk-4.0-dev libxtst-dev
```

### Install Wrye Bash dependencies
If you installed the Python version listed for Wrye Bash (3.12 at the time of writing), you can probably just do `pip install -r requirements.txt`.

But if you're like me (I installed Python 3.13) or want to step through each dependency yourself, open up `requirements.txt` and go through each dependency one by one. If the dependency is listed as only for Win32, you don't need it of course. Since I'm on Python 3.13, I can't ensure the pinned versions in the requirements file are present, so I just used the highest available. You can skip the dependencies listed in `requirements-scripts.txt` if you don't plan on *packaging* Wrye Bash (so either just running it, or coding for it but not creating any releases).

wxPython will be the longest one to install, since it has a long build process. This is also really the only one that might fail for you if you didn't set up your dependencies correctly, so keep an eye on that one.


## Done
Everything should be good to go now as far as Wrye Bash is concerned. Now as for installing your games in a way for Wrye Bash to find them...well I haven't gotten that far (yet).