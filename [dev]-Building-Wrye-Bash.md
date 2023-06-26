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

### Wrinkles

Better build from a fresh (or fetched) clone - backing up the contents of your repo may fail nasty:

<details>

	MrD@MrsD  /c/Dropbox (Personal)/eclipse_workspaces/python/wrye-bash (nightly)
	$ python "scripts\build.py"                                                  
	Building on Python 3.11.1 (tags/v3.11.1:a7a450f, Dec  6 2022, 19:58:39) [MSC v.1934 64 bit (AMD64)]
	Your repository is dirty (you have uncommitted changes).
	Traceback (most recent call last):
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\scripts\build.py", line 532, in <module>
		with clean_repo():
	  File "C:\Users\MrD\AppData\Local\Programs\Python\Python311\Lib\contextlib.py", line 137, in __enter__
		return next(self.gen)
			   ^^^^^^^^^^^^^^
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\scripts\build.py", line 499, in clean_repo
		repo.stash(
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\pygit2\repository.py", line 1198, in stash
		check_error(err)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\pygit2\errors.py", line 65, in check_error
		raise GitError(message)
	_pygit2.GitError: cannot create blob from 'C:/Dropbox (Personal)/eclipse_workspaces/python/wrye-bash/.__/_appdata/LOOT/Skyrim Special Edition/': it is a directory

</details>

Also if you are on dropbox like me better disable syncing (but re-enable back cause you want to sync the distributed files duh).

#### `comtypes` error

<details>

	MrD@MrsD  /c/Dropbox (Personal)/eclipse_workspaces/python/wrye-bash/.__/wrye-bash-clone/wrye-bash (nightly)
	$ python "scripts\build.py"
	Creating python source distributable...                   
	Building executable...
	pdfviewer using PyMuPDF (GPL)
	1384 INFO: Could not import comtypes.gen, trying to create it.
	1385 INFO: Created comtypes.gen directory: 'C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\comtypes\gen'
	1385 INFO: Writing __init__.py file: 'C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\comtypes\gen\__init__.py'
	1392 INFO: Using writeable comtypes cache directory: 'C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\comtypes\gen'
	1620 INFO: Extra DLL search directories (AddDllDirectory): ['C:\\Users\\MrD\\.virtualenvs\\venvs\\wrye-bash-311\\Lib\\site-packages\\numpy\\.libs']
	1621 INFO: Extra DLL search directories (PATH): ['C:\\Users\\MrD\\.virtualenvs\\venvs\\wrye-bash-311\\Lib\\site-packages\\wx', 'C:\\Users\\MrD\\.virtualenvs\\venvs\\wrye-bash-311\\Scripts', 'C:\\Program Files (x86)\\Cuminas\\Docum
	ent Express DjVu Plug-in', 'C:\\Program Files (x86)\\Razer Chroma SDK\\bin', 'C:\\Program Files\\Razer Chroma SDK\\bin', 'C:\\WINDOWS\\system32', 'C:\\WINDOWS', 'C:\\WINDOWS\\System32\\Wbem', 'C:\\WINDOWS\\System32\\WindowsPowerSh
	ell\\v1.0', 'C:\\WINDOWS\\System32\\OpenSSH', 'C:\\Program Files\\Intel\\WiFi\\bin', 'C:\\Program Files\\Common Files\\Intel\\WirelessCommon', 'C:\\Program Files (x86)\\Intel\\Intel(R) Management Engine Components\\DAL', 'C:\\Prog
	ram Files\\Intel\\Intel(R) Management Engine Components\\DAL', 'C:\\Program Files (x86)\\IDEMIA\\AWP\\Dlls', 'C:\\Program Files\\IDEMIA\\AWP\\Dlls', 'C:\\Program Files\\Redis', 'C:\\Users\\MrD\\AppData\\Local\\Microsoft\\WindowsAp
	ps', 'C:\\WINDOWS\\System32\\OpenSSH', 'C:\\Program Files\\Docker\\Docker\\resources\\bin', 'C:\\ProgramData\\DockerDesktop\\version-bin', 'C:\\Users\\MrD\\.virtualenvs\\venvs\\numerico-311\\Lib\\site-packages\\osgeo', 'C:\\_\\Git
	\\cmd', 'C:\\Users\\MrD\\.cargo\\bin', 'C:\\Users\\MrD\\AppData\\Local\\Microsoft\\WindowsApps', 'C:\\Program Files\\Intel\\WiFi\\bin', 'C:\\Program Files\\Common Files\\Intel\\WirelessCommon', 'C:\\Program Files\\JetBrains\\Intel
	liJ IDEA 2023.1.2\\bin']
	Traceback (most recent call last):
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\win32ctypes\pywin32\pywintypes.py", line 35, in pywin32error
		yield
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\win32ctypes\pywin32\win32api.py", line 229, in EndUpdateResource
		_resource._EndUpdateResource(handle, discard)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\win32ctypes\core\cffi\_resource.py", line 123, in _EndUpdateResource
		check_false(
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\win32ctypes\core\cffi\_util.py", line 81, in __call__
		self._raise_error(function_name)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\win32ctypes\core\cffi\_util.py", line 92, in _raise_error
		raise exception
	OSError: [WinError 5] Access is denied

	During handling of the above exception, another exception occurred:

	Traceback (most recent call last):
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build.py", line 533, in <module>
		main(parsed_args)
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build.py", line 449, in main
		with build_executable():
	  File "C:\Users\MrD\AppData\Local\Programs\Python\Python311\Lib\contextlib.py", line 137, in __enter__
		return next(self.gen)
			   ^^^^^^^^^^^^^^
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build.py", line 270, in build_executable
		PyInstaller.__main__.run([
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\PyInstaller\__main__.py", line 180, in run
		run_build(pyi_config, spec_file, **vars(args))
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\PyInstaller\__main__.py", line 61, in run_build
		PyInstaller.building.build_main.main(pyi_config, spec_file, **kwargs)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\PyInstaller\building\build_main.py", line 1030, in main
		build(specfile, distpath, workpath, clean_build)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\PyInstaller\building\build_main.py", line 952, in build
		exec(code, spec_namespace)
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build\standalone\pyinstaller.spec", line 135, in <module>
		exe = EXE(pyz,
			  ^^^^^^^^
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\PyInstaller\building\api.py", line 584, in __init__
		self.__postinit__()
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\PyInstaller\building\datastruct.py", line 184, in __postinit__
		self.assemble()
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\PyInstaller\building\api.py", line 680, in assemble
		winresource.RemoveAllResources(build_name)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\PyInstaller\utils\win32\winresource.py", line 245, in RemoveAllResources
		win32api.EndUpdateResource(hsrc, False)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\win32ctypes\pywin32\win32api.py", line 228, in EndUpdateResource
		with _pywin32error():
	  File "C:\Users\MrD\AppData\Local\Programs\Python\Python311\Lib\contextlib.py", line 155, in __exit__
		self.gen.throw(typ, value, traceback)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\win32ctypes\pywin32\pywintypes.py", line 37, in pywin32error
		raise error(exception.winerror, exception.function, exception.strerror)
	win32ctypes.pywin32.pywintypes.error: (5, 'EndUpdateResource', 'Access is denied')

</details>

Importing `comtypes.client` as directed [here](https://stackoverflow.com/a/3900683/281545) solves it:


	$ python
	Python 3.11.4 (tags/v3.11.4:d2340ef, Jun  7 2023, 05:45:37) [MSC v.1934 64 bit (AMD64)] on win32
	Type "help", "copyright", "credits" or "license" for more information.
	>>> import comtypes.client                                            
	>>> ^Z

#### `nsis` error

<details>

	$ python "scripts/build.py"
	Building on Python 3.11.4 (tags/v3.11.4:d2340ef, Jun  7 2023, 05:45:37) [MSC v.1934 64 bit (AMD64)]
	Your repository is dirty (you have uncommitted changes).
	Creating python source distributable...
	Building executable...
	pdfviewer using PyMuPDF (GPL)
	742 INFO: Imported existing <module 'comtypes.gen' from 'C:\\Users\\MrD\\.virtualenvs\\venvs\\wrye-bash-311\\Lib\\site-packages\\comtypes\\gen\\__init__.py'>
	742 INFO: Using writeable comtypes cache directory: 'C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\comtypes\gen'
	925 INFO: Extra DLL search directories (AddDllDirectory): ['C:\\Users\\MrD\\.virtualenvs\\venvs\\wrye-bash-311\\Lib\\site-packages\\numpy\\.libs']
	925 INFO: Extra DLL search directories (PATH): ['C:\\Users\\MrD\\.virtualenvs\\venvs\\wrye-bash-311\\Lib\\site-packages\\wx', 'C:\\Users\\MrD\\.virtualenvs\\venvs\\wrye-bash-311\\Scripts', 'C:\\Program Files (x86)\\Cuminas\\Docume
	nt Express DjVu Plug-in', 'C:\\Program Files (x86)\\Razer Chroma SDK\\bin', 'C:\\Program Files\\Razer Chroma SDK\\bin', 'C:\\WINDOWS\\system32', 'C:\\WINDOWS', 'C:\\WINDOWS\\System32\\Wbem', 'C:\\WINDOWS\\System32\\WindowsPowerShe
	ll\\v1.0', 'C:\\WINDOWS\\System32\\OpenSSH', 'C:\\Program Files\\Intel\\WiFi\\bin', 'C:\\Program Files\\Common Files\\Intel\\WirelessCommon', 'C:\\Program Files (x86)\\Intel\\Intel(R) Management Engine Components\\DAL', 'C:\\Progr
	am Files\\Intel\\Intel(R) Management Engine Components\\DAL', 'C:\\Program Files (x86)\\IDEMIA\\AWP\\Dlls', 'C:\\Program Files\\IDEMIA\\AWP\\Dlls', 'C:\\Program Files\\Redis', 'C:\\Users\\MrD\\AppData\\Local\\Microsoft\\WindowsApp
	s', 'C:\\WINDOWS\\System32\\OpenSSH', 'C:\\Program Files\\Docker\\Docker\\resources\\bin', 'C:\\ProgramData\\DockerDesktop\\version-bin', 'C:\\Users\\MrD\\.virtualenvs\\venvs\\numerico-311\\Lib\\site-packages\\osgeo', 'C:\\_\\Git\
	\cmd', 'C:\\Users\\MrD\\.cargo\\bin', 'C:\\Users\\MrD\\AppData\\Local\\Microsoft\\WindowsApps', 'C:\\Program Files\\Intel\\WiFi\\bin', 'C:\\Program Files\\Common Files\\Intel\\WirelessCommon', 'C:\\Program Files\\JetBrains\\Intell
	iJ IDEA 2023.1.2\\bin']
	Creating standalone distributable...
	Creating installer distributable...
	Downloading NSIS 3.08...
				 nsis.zip  -----  [100.00%]     2.24MB/2.24MB
	Traceback (most recent call last):
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build.py", line 509, in clean_repo
		yield
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build.py", line 533, in <module>
		main(parsed_args)
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build.py", line 455, in main
		pack_installer(args.nsis, args.version, version_info)
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build.py", line 312, in pack_installer
		nsis_root = get_nsis_root(nsis_path)
					^^^^^^^^^^^^^^^^^^^^^^^^
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build.py", line 233, in get_nsis_root
		os.rename(
	PermissionError: [WinError 5] Access is denied: 'C:\\Dropbox (Personal)\\eclipse_workspaces\\python\\wrye-bash\\.__\\wrye-bash-clone\\wrye-bash\\scripts\\build\\nsis-3.08' -> 'C:\\Dropbox (Personal)\\eclipse_workspaces\\python\\wr
	ye-bash\\.__\\wrye-bash-clone\\wrye-bash\\scripts\\build\\nsis'

	During handling of the above exception, another exception occurred:

	Traceback (most recent call last):
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build.py", line 532, in <module>
		with clean_repo():
	  File "C:\Users\MrD\AppData\Local\Programs\Python\Python311\Lib\contextlib.py", line 155, in __exit__
		self.gen.throw(typ, value, traceback)
	  File "C:\Dropbox (Personal)\eclipse_workspaces\python\wrye-bash\.__\wrye-bash-clone\wrye-bash\scripts\build.py", line 516, in clean_repo
		repo.stash_pop(index=0)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\pygit2\repository.py", line 1259, in stash_pop
		payload.check_error(err)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\pygit2\callbacks.py", line 98, in check_error
		check_error(error_code)
	  File "C:\Users\MrD\.virtualenvs\venvs\wrye-bash-311\Lib\site-packages\pygit2\errors.py", line 65, in check_error
		raise GitError(message)
	_pygit2.GitError: 425 conflicts prevent checkout

</details>

What the code tries to do is unzip nsis into `scripts/build/nsis` - download `nsis-3.08.zip` from [sourceforge](https://sourceforge.net/projects/nsis/files/NSIS%203/3.08/nsis-3.08.zip/download) and extract the contents of `nsis-3.08.zip/nsis-3.08` folder to `scripts/build/nsis` dir to the best of your ability (note the permission errors appear also in explorer culminating in the one that tells you you have to get permission from `Users\you` - I gave up and extracted from inside 7zip).