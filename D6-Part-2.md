# Goshen's section of lists of files

 ### These files are within the **/battleships folder.** (which contains the /src and /resources folders)
- **build.sh** This is the build script for Linux and macOS. This contains the logic that carries out the build steps.
- **clean.sh** This cleans the data files
- **contributors.txt** This text file has names of contributors to the project
- **out.log** This is the game's compiler
- **run.sh** This detects the operating system and attempts to run the game accordingly
- **README.md** This text file shows how to run the program

### **/lib folder.** 
- **cygpath** A program that converts Unix and Windows format paths, or output system path information. ie. Windows native filenames to Cygwin POSIX-style pathnames and vice versa
- **/lib/godly folder**
  - **libSGSDK.dylib** This file is referenced during runtime in order to perform certain functions on an as-needed basis.
- **/lib/mac folder**
  - **libSGSDK.dylib** This file is referenced during runtime in order to perform certain functions on an as-needed basis.
- **/lib/sdl13 folder**
  - **libSGSDK.dylib** This file is referenced during runtime in order to perform certain functions on an as-needed basis.
- **/lib/win folder** This folder contains files which has sets of code and data for carrying out a particular activity in windows.
  - **jpeg.dll**
  - **libfreetype-6.dll**
  - **libogg-0.dll**
  - **libpng12-0.dll**
  - **libpng13.dll**
  - **libtiff-3.dll**
  - **libvorbis-0.dll**
  - **libvorbisfile-3.dll**
  - **mikmod.dll**
  - **ogg.dll**
  - **SDL_gfx.dll**
  - **SDL_image.dll**
  - **SDL_mixer.dll**
  - **SDL_net.dll**
  - **SDL_ttf.dll**
  - **SDL.dll**
  - **SGSDK.dll**
  - **smpeg.dll**
  - **swingame.rc** This has a SwinGame.ico inside
  - **zlib1.dll**

- **/Resources folder.**
Details for splash and explosions for the animation upon application opening  
- Resources/anminations/splash.txt 
Details for the SwinGame splash animation  
- Resources/anminations/startup.txt  
Directory for files and folders, also includes text for dialog, and dialog error sounds
- Resources/bundles/FileDialog.txt   
Loads all the resources used by splash screen
- Resources/bundles/splash.txt
Fonts used for SwinGame 
- Resources/fonts/arial.ttf  
- Resources/fonts/cour.ttf  
- Resources/fonts/ffaccess.ttf  
- Resources/fonts/maven_pro_regular.ttf  
Images used for SwinGame 
- Resources/images/FileDialog_Active.png  
- Resources/images/FileDialog_Background.png  
- Resources/images/FileDialog_Inactive.png  
- Resources/images/FileDialog_Scroll.png  
- Resources/images/FileDialog_ScrollSmall.png  
- Resources/images/SplashBack.png  
- Resources/images/SwinGameAni.jpg  
- Resources/images/SwinGameAni.png  
- Resources/images/Swinburne.jpg  
Images used for the Battleship Game
- deployment/ ship selection screen
  - Resources/images/deploy.jpg  
- deployment/ ship selection button 
  - Resources/images/deploy_button_hl.png  

- ship placement buttons 
  - Resources/images/deploy_dir_button_horiz.png  
  - Resources/images/deploy_dir_button_vert.png  
- start/ play button 
  - Resources/images/deploy_play_button.png  
- randomise button
  - Resources/images/deploy_randomize_button.png  
- discover screen 
  - Resources/images/discover.jpg  
- explosion sprites
  - Resources/images/explosion.png  
- folder icons 
  - Resources/images/fdFile.png  
  - Resources/images/fdFolder.png  
- loader bar at empty and full stages 
  - Resources/images/loader_empty.png  
  - Resources/images/loader_full.png  
- loading page or main page 
  - Resources/images/main_page.jpg  
- Various Ships at vertical and horizontal orientations 
  - Resources/images/ship_deploy_horiz_1.png  
  - Resources/images/ship_deploy_horiz_2.png  
  - Resources/images/ship_deploy_horiz_3.png  
  - Resources/images/ship_deploy_horiz_4.png  
  - Resources/images/ship_deploy_horiz_5.png  
  - Resources/images/ship_deploy_vert_1.png  
  - Resources/images/ship_deploy_vert_2.png  
  - Resources/images/ship_deploy_vert_3.png  
  - Resources/images/ship_deploy_vert_4.png  
  - Resources/images/ship_deploy_vert_5.png  
- splash images, when shots are missed
  - Resources/images/splash.png  
Details regarding placement/ colours of panels, found in the game
- Resources/panels/FileDialog.txt
Sound files used for SwinGame   
- Resources/sounds/SwinGameStart.ogg  
- Resources/sounds/SwinGameStart.wav
Sound files used for Battleships  
- Resources/sounds/error.wav  
- Resources/sounds/hit.wav  
Icons used for SwinGame
- Resources/SwinGame.icns  
- Resources/SwinGame.ico
Data regarding high scores  
- Resources/highscores.txt  
 
### **/src folder**. This holds the source files of the game.

- **DeploymentController.vb**  This controller controls the player's actions during the deployment phase
- **DiscoveryController.vb** This handles input during the discovery phase of the game. (handles the battle phase)
- **EndingGameController.vb** This manages interactions at the end of a game. Draws the game screen and win/lose state.
- **GameController.vb** This controls the game; managing user input, displays the current state of the game.
- **GameLogic.vb** This is a module that opens the graphics window for the game, and loops until it's been told to close
- **GameResources.vb** This class stores all of the Game Media Resources. (eg. fonts, image graphics, buttons, sounds, music)
- **GameState.vb** This represents the state of the Battleships gameplay. This is used to control the actions and view displayed to the player.
- **HighScoreController.vb** This controls displaying and collecting highscore data, and can save scores to a file.
- **MenuController.vb** This handles the drawing and user interactions from the menus ingame.(main menu, game menu and settings)
- **UtilityFunctions.vb** This includes utility methods for drawing and interacting with the Mouse.

### **/src/Model folder**. This contains all the models of everything you see in the game.
- **AIHardPlayer.vb** The code for the Hard AI player.
- **AIMediumPlayer.vb** The code for the Medium AI player.
- **AIOption.vb** The enum for the different difficulty levels for AI.
- **AIPlayer.vb** A type of player. Inherits from Player. This code simulates a human player's actions.
- **AttackResult.vb** Gives the result after attack (miss/hit- what ship if applicable).
- **BattleShipsGame.vb** This adds the two players to the game, ensuring that both players have all their ships deployed before starting. Also allows players to shoot and swap turns. It will also check if any players are destroyed.
- **Direction.vb** An enun that dictates the direction a ship can be oriented (left/right, up/down).
- **ISeaGrid.vb** This interface defines the read only interface of a Grid. This allows each player to see and attack their opponent's grid.
- **Player.vb** This class holds all the data and functions a player needs. (their own player grid, enemy grid etc.)
- **ResultOfAttack.vb** An enum for the results of a shot. (hit, miss, destroy, already shot, destroyed all)
- **SeaGrid.vb** This is the grid upon which the ships are deployed. It is viewable via the ISeaGrid interface as a read only grid. Used in conjunction with SeaGridAdapter to mask the position of ships.
- **SeaGridAdapter.vb** This allows change in a sea grid view. It changes a sea tile into a ship tile when a ship resides over it.
- **Ship.vb** This is a ship class. It has all details about itself. (name,size,num of hits taken, location) It can add and remove ship tiles, and can tell when its deployed/destroyed.
- **ShipName.vb** The enum for all the ship names in the game.
- **Tile.vb** This class tile knows its location on the grid, if it is a ship or not, and if it has been shot before
- **TileView.vb** This is the enum for the values visible for a given tile. If it's a ship, sea, if it was attacked but missed, if theres a ship present, if a ship was hit.