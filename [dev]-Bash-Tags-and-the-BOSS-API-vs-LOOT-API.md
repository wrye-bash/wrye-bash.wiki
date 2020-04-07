As of 305 Wrye Bash bundles the LOOT API and gathers Bash Tags suggestions from the following 5 sources in increasing priority:

- Plugin Header (in the plugin description)
- `Mopy\Bash Patches\GAME\taglist.yaml` - bundled with Bash, used if all other fails. Do not modify this file
- masterlist.yaml - `C:\Users\USER\AppData\Local\LOOT\GAME\masterlist.yaml`
- userlist.yaml - `C:\Users\USER\AppData\Local\LOOT\GAME\masterlist.yaml`
- `[GAME]\Data\BashTags\[PLUGIN NAME].txt`
- Manual Bash Tags. Manual bash tags override all 4 of the (automatic) sources listed above. Can be set by the user in the
mods list. Bash will remember them on restart.

Bash will combine the tags from those sources in decreasing priority (sources may remove tags, especially manual). If the
LOOT API is not available (for new games for instance) Bash will only have the plugin header, bashtags files and manual tags.

As of 304.3 Wrye Bash was still using the BOSS API and gathering Bash Tags from the taglist.txt, masterlist.txt, userlist.txt
BOSS equivalent files.

All future versions of Wrye Bash starting with version 305 will include updated taglist.yaml files.  The same with previous versions new taglist files are not posted anywhere on the GitHub repository or on the Nexus (but can be found in `Mopy\Bash Patches\GAME\taglist.yaml` in the python source).  The LOOT API will only look for its files therefore files like taglist.txt will be ignored by the API.

##### update_taglist.py

As with all previous versions there are no end user scripts or files packaged with the release version of Wrye Bash to generate a new taglist.yaml.

Before 307, this script was called `mktaglist.py`. In 304.3, it utilized the BOSS masterlist. For 305 or higher, it utilizes the LOOT masterlist. Users can attempt to use the update_taglist.py script to generate a new taglist however, this is not supported by the Wrye Bash team. End users are expected to have working knowledge of the LOOT API, Python, and be able to make all necessary changes to update_taglist.py when attempting to use it.