## Wrye Bash 307 BodySlide Installation


Wrye Bash 307 and greater has the ability to manage [BodySlide and Outfit Studio](http://www.nexusmods.com/skyrim/mods/49015/?) like any other mod package, allowing you to install and uninstall BodySlide data with the same level of control you have come to expect with Wrye Bash.

The example screenshots in this document show Wrye Bash for Skyrim Legendary Edition, but the process is similar, if not identical for Fallout 4 and Skyrim Special Edition.

![Wrye Bash Main Screen](images/guide/bodyslide-install/wrye-bash-first-screen.png)

#### Installing BodySlide and Outfit Studio
1. To begin installation, download [Bodyslide](http://www.nexusmods.com/skyrim/mods/49015/?) from the Nexus and place it in your `Bash Installers` folder for the game you will be installing it for.

2. Launch Wrye Bash for the target game and select your Installers tab.

3. Locate the BodySlide BAIN package and move it into your preferred install position. It is recommended that you place it under it's own marker so you can locate it and other BodySlide-related packages in your mod list more easily.

4. Select the package and review the information in the package details panel.
  In this example the `00 Bodyslide` package that contains the main Bodyslide files, `02 UUNP` for the Universal UNP Bodyslide shape data, and `Physics UUNP` to install the SKSE plugins necessary for physics support have been selected. This will vary slightly for FO4 and SSE of course due to differences in package contents.

![Package Details Panel](images/guide/bodyslide-install/wb-bs-details.png) 

5. Review the Skips tab in the package info panel.
  Notice the executble files have been skipped: as a measure of security, Wrye Bash does not install executable files. Therefore the two .exe files will need to be installed manually.

![Package skip info](images/guide/bodyslide-install/wb-bs-skipped.png)

6. After you have verified everything is ready to install, right click the package, select "Install" and wait for the installation to complete. 

![BS Installing](images/guide/bodyslide-install/wb-bs-installing.png)

7. Once the installer completes, you will now need to install the executable files that are skipped. Right-click the BodySlide package and select "Open" (or double-click) to open it in your compressed archive manager. This example uses 7Zip, but the process is similar in WinRAR and other utilities.

![open BS package](images/guide/bodyslide-install/wb-bs-open.png)

8. Once the archive opens in your manager, find the `00 Bodyslide` folder, drill down from that folder to the `Bodyslide` folder, and open it.

![drill down into the package](images/guide/bodyslide-install/wb-bs-7zip-bs-folder.png)

9. Once you find the Bodyslide.exe files listed above, you're in the right spot. Leave your archive manager running and Alt+Tab back to your Windows desktop.
10. Use Windows Explorer file manager to open your game folder and navigate to the Data folder. You will need to drill down from there to find where BodySlide lives.

​       ![Skyrim Data Folder](images/guide/bodyslide-install/wb-bs-bodyslide-folder.png) 

 - In Skyrim LE and SSE, this will be in `Data\CalienteTools\BodySlide\`
 - In Fallout 4, this will be in `Data\Tools\BodySlide`
11. Once you arrive at your BodySlide folder, it should look similar to the above with no exe files present. Leave the window open and Alt-Tab back to your archive manager.
12. Drag and drop the BodySlide executables into the BodySlide folder.

![Drag and drop](images/guide/bodyslide-install/wb-bs-getting-ready-to-drag.png)

13. Once the files copy in from the archive, your BodySlide installation is complete.

![Drag and drop result](images/guide/bodyslide-install/wb-bs-final.png)

14. You can now run BodySlide to complete the initial game selection setup. Double-click either the 64-bit executable (BodySlide x64.exe) or the regular 32-bit executable and select the game you are installing for.

![select your game](images/guide/bodyslide-install/wb-bs-choose-game.png)

15. BodySlide should now run as usual.

![BodySlide Running](images/guide/bodyslide-install/wb-bs-bodyslide-bs-app.png)

---
###### Congratulations, you now have a working installation of BodySlide / Outfit Studio!
*Pro-Tip:* You can create a shortcut to BodySlide x64.exe (or bodyslide.exe) and drag it into the `mopy\apps` directory to create a shortcut which will allow you to start BodySlide from within Wrye Bash. The icon will appear on the bottom bar with all of the other utility icons.

**NOTE:** after your first run of BodySlide, Wrye Bash will detect the changes in the BodySlide settings and log files. This is completely normal since technically the stock file has been overwritten by your custom settings. You can disegard the yellow square icon as long as the entire name of the package does not have a yellow highlight.

---
#### BONUS - Adding mods containing Bodyslide Data

Wrye Bash also supports mods that include BodySlide data such as armor and custom shape mods. These are managed as part of the mod just like any other package. No manual copying is needed for mods that include regular BodySlide shape and slider data.

![adding sliders is easy](images/guide/bodyslide-install/wb-bs-adding-sliders.png)

### Keeping your BodySlide executables safe: another way to manage your BodySlide installation

Since Wrye Bash does not manage the BodySlide executable files, this work-around will prevent them from being deleted during a "Clean Data" operation.

1. Create a folder anywhere on your computer to store the .EXE files from BodySlide. This can be anywhere on your machine, but in this example we will create it under the Skyrim Special Edition folder named `BodyslideEXE`.
    ![](images/guide/bodyslide-install/bodyslide_folder.png)

2. Open the BodySlide archive and drill down to where the BodySlide exe files are located.

3. Drag and drop the executable files into the new `BodySlideEXE` folder.
    ![Drag and drop](images/guide/bodyslide-install/bs-drag-drop-exes.png)

4. In another Explorer window, navigate to your game's `Data` folder, then into the BodySlide home folder, then right click in the path bar and select "Copy as text". This will copy the path to the main BodySlide folder.

    ![](images/guide/bodyslide-install/bs-path-to-bodyslide-folder.png)

5.  While keeping your `BodySlideEXE` folder open in one windows, open another Explorer window and navigate the Apps folder under your Wrye Bash home folder. Normally this is named `Mopy\Apps`.

6. Create a shortcut from the `BodySlide.exe` or `BodySlide x64.exe` in the `BodySlideEXE` folder to your `Mopy\Apps` folder. 
    ![](images/guide/bodyslide-install/bs-create-shortcut-to-apps.png)

7. Right click the new shortcut and select Properties.

8. Clear the "Start in" properties box, and add the path from step 4 into the box. This instructs the shortcut to run the program from the BodySlide folder. 

    ![](images/guide/bodyslide-install/bs-paste-path-in-start-in-box.png)

   ​
9. Click OK to save the shortcut changes.

10. Now BodySlide will be available as an icon at the bottom of your Wrye Bash window. You can either run the program from `Mopy\Apps` or from the app shortcut icon inside Wrye Bash.