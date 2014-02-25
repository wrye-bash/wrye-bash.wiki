So you want to make a release? Just follow this handy guide. (Note: not shown is pushing your changes to the online repository, you should probably do this after every step where you make changes to the repository.)

### Preparing the Repository

1. Create a `release-` branch from the `develop` branch for all the release-specific stuff, like changing version numbers:

    ```
    git checkout develop
    git checkout -b release-<version>
    ```

2. Make your desired code changes in the `release-` branch.

3. Merge your changes into the `master` branch, using

    ```
    git checkout master
    git merge --no-ff release-<version>
    ```

4. If you made any changes in `release-` that should be preserved for the next release, also merge them into `develop`.

5. Delete the `release-` branch:

   ```
   git branch -d release-<version>
   git push origin :release-<version>
   ```

6. Run the `scripts/Build All Packages.bat` script. This will create an installer, an archive for the Standalone build, and an archive for the Python build in the `scripts/dist` folder. The packaging scripts require additional utilities to be installed, like [py2exe](http://www.py2exe.org/) and [NSIS Unicode](http://www.scratchpaper.com/).

### On GitHub

7. Now we need to tag the release in the repository. It's easiest to do this at the same time as uploading the packages, so make sure at this point that you have pushed all your changes to the online repository, then go to the repository's [Releases](https://github.com/wrye-bash/wrye-bash/releases) page.

8. Click the "Draft a new release button". For the tag version field, use something of the format `v<version>`, like all the other tags. Make sure that the target is the `master` branch. For the release title, use `Wrye Bash v<version>`. 

9. In the description box, you can put some information, eg. the changelog. It might be a good idea to have a template for this...

10. Drag 'n' drop the 3 packages you generated into the box where it says to. Wait until all 3 packages are listed.

11. Click the "Publish release" button. The page will refresh - copy the URL.

### On The Nexus

For each file entry:

1. Update the version number.
2. Update the description. This should be done to the template in the `meta` repository first, then copied in.
3. Upload the packages you generated, and mark the existing current packages as old.

### On The BethSoft Forums

For each of Bash's threads:

1. Make a post announcing the release, with a link using the URL you copied.
2. Add the changelog to the OP. This should be done to the template in the `meta` repository first, then copied in.
3. Regenerate the second post. The script for this hasn't been written yet, but when it is, it will go in the `dev-tools` repository.