Previously Wrye Bash was packaged with a taglist.txt file for Bash Tag suggestions.  This was only made by the Wrye Bash team at the time of release.  As of 304.3 Wrye Bash was still using the BOSS API and gathering Bash Tags from the following 5 sources.

- taglist.txt
- userlist.txt
- masterlist.txt
- Plugin Header
- Manual Bash Tags. Manual bash tags override all 4 of the sources listed above.

As of 305 Wrye Bash uses the LOOT API and gathers Bash Tags from the following 5 sources.

- taglist.yaml
- userlist.yaml
- masterlist.yaml
- Plugin Header
- Manual Bash Tags. Manual bash tags override all 4 of the sources listed above.

As with all previous versions there are no end user scripts or files packaged with the release version of Wrye Bash to generate a new taglist.  Generating a new taglist is not necessary since the API uses 4 other sources in addition to the taglist.

The mktaglist.py file for 304.3 utilizes the BOSS masterlist.  The mktaglist.py file for 305 or higher utilizes the LOOT masterlist. Users can attempt to use the mktaglist.py to generate a new taglist however, this is not supported by the Wrye Bash team.  End users are expected to have working knowledge of the BOSS or LOOT API, Python, and be able to make all necessary changes to mktaglist.py when attempting to use it.

All future versions of Wrye Bash starting with version 305 will include updated taglist.yaml files.  The same with previous versions new taglist files are not posted anywhere on the GitHub repository or on the Nexus.  The LOOT API will only look for its files therefore files like taglist.txt will be ignored by the API.  However, all BOSS sources are not needed and provide no additional benefit to Wrye Bash since all the same sources are available with LOOT and the LOOT API.

One of the unfortunate consequences of the LOOT API is the virtual redundancy of great programs like the BOSS Userlist Manager.