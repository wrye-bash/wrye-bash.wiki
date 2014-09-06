- Right Click on Column Header -> Full Refresh: BAIN scans every file in the
Data directory, and recalculates the CRCs of every file that it cares about
(i.e. it skips files like .exe, .dll (except OBSE plugins), etc). Then it also
does a 'Refresh' of each BAIN package.
- Right Click on Column Header -> Refresh Data: Similar to full Refresh in that
is scans the Data directory again. However, here it will only calculate CRCs of
files that have had their timestamp or filesize changed. This is the one you'd
want to run if you've edited files, since it takes quite a bit less time.
- Right Click on an installer -> Refresh: Refreshes the contents of a BAIN
package. For an archive, this just means telling 7z to list the files and CRCs
of the archive, then remembering that answer. For Projects, this means scanning
the folder and recalculating CRCs of each file inside. You would do this if you
made changes to an installer, no the data directory.
- The 'silent refresh'. Anytime Wrye Bash looses focus, then later regains it,
it does this silent refresh. In that refresh it scans the Data folder for new
ESPs/ESMs or changes to their timestamp (load order), it scans the INI Tweaks
folder for new tweaks, it scans your save game folder for new save games. And
if the Installers Tab is active, it will also scan the Oblivion Mods folder for
new installers and changed installers/BCFs. If it detects any of these, it will
automatically do a 'Refresh' on those changed/added packages. So basically this
makes doing a manual 'Refresh' on a package pointless...unless you have the
'Auto-Refresh Projects' option disabled, or you right click on a project and
select 'Don't Refresh'. These two options would make BAIN ignore either all
Projects, or that specific one. It makes sense to do this sometimes, as by far
just scanning one project for changes take much longer than rescanning the info
on your archives.

So:

- I changed a file in the Data folder! -> Do a 'Refresh Data'.
- I changed a file in a project! -> Do a 'Refresh' on that project.
- I changed a file in the Data folder/project, but BAIN didn't see it ->
probably because the file size stayed the same, as did its 'modification
time'. -> Do a 'Full Refresh'.

Originally by Lojack [here](http://forums.bethsoft.com/topic/1227640-relz-wrye-bash/page-6#entry18589240)
