## Initial Setup:
1. Obtain a copy of Halo 2 for Windows Vista
2. When installing make sure Full install do not start is selected (other option will cause issues)
3. If you have a product key you can activate however activation is not required.
4. After installation download latest release of H2v Online Launcher.
5. Drag launcher in installation (root) folder.
6. Run the launcher and select the Update button
7. Then either hit play.
8. When on the main menu select the Network option not the LIVE option.

#### If you are having issues opening the launcher or seeing games. First delete your xlive.ini and try running. If that doesn't work then delete xlive.dll and h2online.exe then redownload the latest version of the launcher.

## Hosting Setup:
1. Port forward 1000-1006 UDP (1001, 1002, 1003, 1004, 1005, and 1006)
2. Go to network tab and hit "Create New Game"
3. To use custom maps all players must have the map in the custom map folder before joining.  In game downloading is currently not available.
4. To create custom game variants go to the settings page on the main menu. 

## Issues:
* Main issues and requests should be posted to the master branch.
* All test build issues should be posted here.

## FAQ
* If people can see your hosted game but cannot join, then ports are not forwarded properly.
* If your game feels like it is in slow motion then your frames per second (FPS) are well above 60.  Limit your frames to fix this issue.
* If you cannot join a game then it is mostly likely you have the same UID number as a player currently in the lobby.  To change it delete the xlive.ini file and have the launcher create a new one. Or manually edit the number (keep the length the same)
* Do not mess with other settings in the xlive.ini unless you know what they are for.
* Command parameter -novsync should only be used if vsync does not work properly, when your monitor refresh rate is higher than 60 Hz, or if you are manually capping fps with an external program (cap at 60)
* Command parameter -monitor:# will play the game on the monitor selected (replace # with monitor, keep in mind 0 represents monitor 1 in computer display settings)