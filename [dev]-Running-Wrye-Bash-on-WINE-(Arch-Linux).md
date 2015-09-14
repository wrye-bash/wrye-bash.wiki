Latest wip built runs on WINE and I post this to detail my experience.

**DISCLAIMER**: I am a complete WINE newbie and the info below is copy pasted from a wonky terminal. Will redo this and clear it up but I find this info useful and certainly wine experts will make much more of it than me.

First I installed WINE from the official repositories:

```
utumno@mrsd-arch ~ $ wine --version
wine-1.7.51
```

Then I proceeded to run the installer:

```
utumno@mrsd-arch ~ $ wine /mnt/win/Users/MrD/Desktop/ZZZ/wrye-bash/scripts/dist/Wrye\ Bash\ 306.201509120212\ -\ Installer.exe
wine: created the configuration directory '/home/utumno/.wine'
fixme:ole:RemUnknown_QueryInterface No interface for iid {00000019-0000-0000-c000-000000000046}
err:ole:marshal_object couldn't get IPSFactory buffer for interface {00000131-0000-0000-c000-000000000046}
err:ole:marshal_object couldn't get IPSFactory buffer for interface {6d5140c1-7436-11ce-8034-00aa006009fa}
err:ole:StdMarshalImpl_MarshalInterface Failed to create ifstub, hres=0x80004002
err:ole:CoMarshalInterface Failed to marshal the interface {6d5140c1-7436-11ce-8034-00aa006009fa}, 80004002
err:ole:get_local_server_stream Failed: 80004002
fixme:ole:RemUnknown_QueryInterface No interface for iid {00000019-0000-0000-c000-000000000046}
err:ole:marshal_object couldn't get IPSFactory buffer for interface {00000131-0000-0000-c000-000000000046}
err:ole:marshal_object couldn't get IPSFactory buffer for interface {6d5140c1-7436-11ce-8034-00aa006009fa}
err:ole:StdMarshalImpl_MarshalInterface Failed to create ifstub, hres=0x80004002
err:ole:CoMarshalInterface Failed to marshal the interface {6d5140c1-7436-11ce-8034-00aa006009fa}, 80004002
err:ole:get_local_server_stream Failed: 80004002
err:module:load_builtin_dll failed to load .so lib for builtin L"winemp3.acm": libmpg123.so.0: cannot open shared object file: No such file or directory
Could not load wine-gecko. HTML rendering will be disabled.
err:module:load_builtin_dll failed to load .so lib for builtin L"winemp3.acm": libmpg123.so.0: cannot open shared object file: No such file or directory
Could not load wine-gecko. HTML rendering will be disabled.
wine: configuration in '/home/utumno/.wine' has been updated.
Wine cannot find the ncurses library (libncursesw.so.5).****
```

Oops - despite those the installer run ![installer on arch](images/wine/Screenshot_2015-09-12_21-34-13.png). The "C:" paths
you see specified turns out are created inside the `/home/utumno/.wine/drive_c/` wine dir.
Wine asked me to install some other packages which I did not do and this may be the root of my problems below. 

Then I proceeded to run Bash (`/mnt/win` is my windows C: drive - of course there are no registry entries
and Bash needs to be passed the path to Oblivion in):

```
utumno@mrsd-arch ~ $ wine /home/utumno/Desktop/ZZZ/wrye-wine/Mopy/Wrye\ Bash.exe -o /mnt/win/GAMES/TESIV/Oblivion/
Wine cannot find the ncurses library (libncursesw.so.5).
fixme:ole:RemUnknown_QueryInterface No interface for iid {00000019-0000-0000-c000-000000000046}
err:module:load_builtin_dll failed to load .so lib for builtin L"winemp3.acm": libmpg123.so.0: cannot open shared object file: No such file or directory
Debug: src/helpers.cpp(140): 'CreateActCtx' failed with error 0x00000103 (no more data available.).
err:winediag:schan_imp_init Failed to load libgnutls, secure connections will not be available.
err:winediag:SECUR32_initNTLMSP ntlm_auth was not found or is outdated. Make sure that ntlm_auth >= 3.0.25 is in your path. Usually, you can find it in the winbind package of your distribution.
fixme:shell:check_flags Unsupported flags: 0024
fixme:shell:check_flags Unsupported flags: 0038
```

At this point I am not sure if Bash run and crashed (see below)- anyway I decided to fix
those errors - after a fair amount of googling (for instance [1](https://bbs.archlinux.org/viewtopic.php?id=195878),
[2](https://bbs.archlinux.org/viewtopic.php?id=139071) and most difficult of all was the libgnutls):

```
[root@mrsd-arch utumno]# pacman -S lib32-ncurses
Packages (1) lib32-ncurses-5.9-3
.....
utumno@mrsd-arch ~ $ wine /home/utumno/Desktop/ZZZ/wrye-wine/Mopy/Wrye\ Bash.exe -o /mnt/win/GAMES/TESIV/Oblivion/
fixme:ole:RemUnknown_QueryInterface No interface for iid {00000019-0000-0000-c000-000000000046}
err:module:load_builtin_dll failed to load .so lib for builtin L"winemp3.acm": libmpg123.so.0: cannot open shared object file: No such file or directory
9:55:03 PM: Debug: src/helpers.cpp(140): 'CreateActCtx' failed with error 0x00000103 (no more data available.).
err:winediag:schan_imp_init Failed to load libgnutls, secure connections will not be available.
err:winediag:SECUR32_initNTLMSP ntlm_auth was not found or is outdated. Make sure that ntlm_auth >= 3.0.25 is in your path. Usually, you can find it in the winbind package of your distribution.
fixme:shell:check_flags Unsupported flags: 0024
fixme:shell:check_flags Unsupported flags: 0038
[root@mrsd-arch utumno]# pacman -S mpg123 # it was not this one
Packages (1) mpg123-1.22.3-1
....
 mpg123-1.22.3-1-x86_64     224.7 KiB   115K/s 00:02 [############################] 100%
utumno@mrsd-arch ~ $ wine /home/utumno/Desktop/ZZZ/wrye-wine/Mopy/Wrye\ Bash.exe -o /mnt/win/GAMES/TESIV/Oblivion/
fixme:ole:RemUnknown_QueryInterface No interface for iid {00000019-0000-0000-c000-000000000046}
err:module:load_builtin_dll failed to load .so lib for builtin L"winemp3.acm": libmpg123.so.0: cannot open shared object file: No such file or directory
9:59:55 PM: Debug: src/helpers.cpp(140): 'CreateActCtx' failed with error 0x00000103 (no more data available.).
err:winediag:schan_imp_init Failed to load libgnutls, secure connections will not be available.
err:winediag:SECUR32_initNTLMSP ntlm_auth was not found or is outdated. Make sure that ntlm_auth >= 3.0.25 is in your path. Usually, you can find it in the winbind package of your distribution.
fixme:shell:check_flags Unsupported flags: 0024
fixme:shell:check_flags Unsupported flags: 0038
[root@mrsd-arch utumno]# pacman -S lib32-mpg123
Packages (2) lib32-libltdl-2.4.6-3  lib32-mpg123-1.22.3-1
 lib32-libltdl-2.4.6-3...    16.9 KiB   112K/s 00:00 [############################] 100%
 lib32-mpg123-1.22.3-1...   119.0 KiB   330K/s 00:00 [############################] 100%
utumno@mrsd-arch ~ $ wine /home/utumno/Desktop/ZZZ/wrye-wine/Mopy/Wrye\ Bash.exe -o /mnt/win/GAMES/TESIV/Oblivion/
fixme:ole:RemUnknown_QueryInterface No interface for iid {00000019-0000-0000-c000-000000000046}
10:09:31 PM: Debug: src/helpers.cpp(140): 'CreateActCtx' failed with error 0x00000103 (no more data available.).
err:winediag:schan_imp_init Failed to load libgnutls, secure connections will not be available.
err:winediag:SECUR32_initNTLMSP ntlm_auth was not found or is outdated. Make sure that ntlm_auth >= 3.0.25 is in your path. Usually, you can find it in the winbind package of your distribution.
fixme:shell:check_flags Unsupported flags: 0024
fixme:shell:check_flags Unsupported flags: 0038
```

Really not sure about this one (__EDIT__: samba not required for Bash to run just squelches the
`err:winediag:SECUR32_initNTLMSP ntlm_auth was not found or is outdated`, `lib32-gnutls` not needed either just squelches `err:winediag:schan_imp_init Failed to load libgnutls`):

```
[root@mrsd-arch utumno]# pacman -S samba
Packages (11) cifs-utils-6.4-1  gamin-0.1.10-8  iniparser-4.0-2  ldb-1.1.21-1
              libbsd-0.7.0-1  libcap-ng-0.7.4-1  libwbclient-4.3.0-1  smbclient-4.3.0-1
              talloc-2.1.3-1  tevent-0.9.25-1  samba-4.3.0-1
....
 gamin-0.1.10-8-x86_64       43.1 KiB   269K/s 00:00 [############################] 100%
 talloc-2.1.3-1-x86_64       53.5 KiB   267K/s 00:00 [############################] 100%
 tevent-0.9.25-1-x86_64      37.1 KiB   232K/s 00:00 [############################] 100%
 ldb-1.1.21-1-x86_64        154.6 KiB   386K/s 00:00 [############################] 100%
 libbsd-0.7.0-1-x86_64      119.6 KiB   342K/s 00:00 [############################] 100%
 iniparser-4.0-2-x86_64      11.5 KiB  0.00B/s 00:00 [############################] 100%
 libcap-ng-0.7.4-1-x86_64    33.6 KiB   210K/s 00:00 [############################] 100%
 libwbclient-4.3.0-1-x...    30.9 KiB   206K/s 00:00 [############################] 100%
 cifs-utils-6.4-1-x86_64     71.2 KiB   274K/s 00:00 [############################] 100%
 smbclient-4.3.0-1-x86_64     5.6 MiB   863K/s 00:07 [############################] 100%
 samba-4.3.0-1-x86_64         4.7 MiB   772K/s 00:06 [############################] 100%
utumno@mrsd-arch ~ $ wine /home/utumno/Desktop/ZZZ/wrye-wine/Mopy/Wrye\ Bash.exe -o /mnt/win/GAMES/TESIV/Oblivion/
fixme:ole:RemUnknown_QueryInterface No interface for iid {00000019-0000-0000-c000-000000000046}
10:15:14 PM: Debug: src/helpers.cpp(140): 'CreateActCtx' failed with error 0x00000103 (no more data available.).
err:winediag:schan_imp_init Failed to load libgnutls, secure connections will not be available.
fixme:shell:check_flags Unsupported flags: 0024
fixme:shell:check_flags Unsupported flags: 0038
[root@mrsd-arch utumno]# pacman -S lib32-gnutls
Packages (5) lib32-gmp-6.0.0-1  lib32-libtasn1-4.5-1  lib32-nettle-3.1.1-1
             lib32-p11-kit-0.23.1-2  lib32-gnutls-3.4.4.1-1
.....
 lib32-gmp-6.0.0-1-x86_64   228.8 KiB   416K/s 00:01 [############################] 100%
 lib32-nettle-3.1.1-1-...   230.3 KiB   480K/s 00:00 [############################] 100%
 lib32-libtasn1-4.5-1-...    33.7 KiB   240K/s 00:00 [############################] 100%
 lib32-p11-kit-0.23.1-...   176.5 KiB   420K/s 00:00 [############################] 100%
 lib32-gnutls-3.4.4.1-...   440.4 KiB   638K/s 00:01 [############################] 100%
```
I am not sure I got it right but still this is a WIP.

Anyway Bash still did not run - I rerun the installer to [install the python version](
https://www.dropbox.com/s/g0ec7qjfn9argog/InstallPythonVersion.txt?dl=0). I let the installer
download and install all python prerequisites which were installed in `/home/utumno/.wine/drive_c/Python27`
(the wine way) - and here is what I got:

```
testing UAC
Traceback (most recent call last):
  File "Wrye Bash Launcher.pyw", line 88, in <module>
  File "bash\bash.pyo", line 364, in main
  File "bash\bosh.pyo", line 10435, in initBosh
  File "bash\bosh.pyo", line 10227, in initDirs
TypeError: sequence item 0: expected string or Unicode, Path found
```

Then I noticed a bug dump in my home folder containing the same stuff that was spit out by the standalone -
hence my comment above that I am not sure if all those libs I installed were needed or Bash just crashed.
Bummer - fixed this and [run the python version](
https://www.dropbox.com/s/akyvc26i1aazbfh/RunPythonVersion.txt?dl=0) as in:

```
utumno@mrsd-arch ~ $ wine /home/utumno/.wine/drive_c/Python27/pythonw.exe /home/utumno/Desktop/ZZZ/wrye-wine-python/Mopy/Wrye\ Bash\ Launcher.pyw -o /mnt/win/GAMES/TESIV/Oblivion/
```

I finally saw a Tkinter window - note the stack overflow in `import wx.lib.iewin`- is this the reason it
was the last time I saw this Tkinter window? The window contained an error on relative paths
(misleading - just bash was not prepared to handle linux paths):

```
testing UAC
Traceback (most recent call last):
  File "Wrye Bash Launcher.pyw", line 88, in <module>
  File "bash\bash.pyo", line 382, in main
  File "bash\bash.pyo", line 364, in main
  File "bash\bosh.pyo", line 10435, in initBosh
  File "bash\bosh.pyo", line 10228, in initDirs
bash.bolt.BoltError: Error creating required Wrye Bash directories.  Please check the settings for the following paths in your bash.ini, the drive does not exist:


A path error was the result of relative paths.  The following paths are causing the errors, however usually a relative path should be fine.  Check your setup to see if you are using symbolic links or NTFS Junctions:

\mnt\win\GAMES\TESIV\Oblivion Mods\Bash Mod Data
\mnt\win\GAMES\TESIV\Oblivion Mods

```

whose fix was to add to the bash.ini absolute paths to the 
"C:\" drive where to create the required Bash dirs:

```
sOblivionMods=C:\Oblivion Mods
sBashModData=C:\Oblivion Mods\Bash Mod Data
```

My last traceback was (surprise!) from liblo:

```
Traceback (most recent call last):
  File "/home/utumno/Desktop/ZZZ/wrye-wine-python/Mopy/Wrye Bash Launcher.pyw", line 88, in <module>
    bash.main()
  File "Z:\home\utumno\Desktop\ZZZ\wrye-wine-python\Mopy\bash\bash.py", line 364, in main
    opts.oblivionPath, bashIni)
  File "bash\bosh.py", line 10438, in initBosh
    import load_order ##: move it from here - also called from restore settings
  File "/home/utumno/Desktop/ZZZ/wrye-wine-python/Mopy/Wrye Bash Launcher.pyw", line 63, in load_module
    mod = imp.load_source(fullname,filename+ext,fp)
  File "bash\load_order.py", line 319, in <module>
    bosh.dirs['userApp'].s)
  File "bash\liblo.py", line 309, in __init__
    _Clo_create_handle(byref(self._DB),game,_enc(gamePath),_enc(userPath))
  File "bash\liblo.py", line 215, in LibloErrorCheck
    raise LibloError(result)
ImportError: caused by <LibloError: u'LIBLO_ERROR_INVALID_ARGS:Given local data path "C:\\users\\utumno\\Local Settings\\Application Data\\Oblivion" is not a valid directory.'>
```

Manually creating a `/home/utumno/.wine/drive_c/users/utumno/Local Settings/Application Data/Oblivion`
dir I finally saw Bash running. Yey!

Still dialogs are broken - but this may very well be related to my wine setup.

TODO: properly rewrite/cleanup this.
