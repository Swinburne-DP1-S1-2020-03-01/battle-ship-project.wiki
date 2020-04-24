## File structure
src
- DeploymentController.vb - controls the players actions during the deployment phase.
- DiscoveryController - Handles the battle phase
- EndingGameControllervb - is responsible for managing the interactions at the end of a game.
- GameController.vb - responsible for controlling the game, managing user input, and displaying the current state of the game.
- GameLogic.vb - responsible for the default game loop
- GameResources.vb
   + Loading all the resources required for the game.
   + Resources include: Fonts, Images, Sounds, Music
   + Display loading screens
   + Play the swingame intro
   + Free the resources.
- HighScoreState.vb: Manage high scores of users. These include loading, updating, displaying and saving.
- MenuController.vb: Manage user interaction and screen drawing of different menus in the game (main menu, game menu and settings menu).
- UtilityFunctions.vb: Miscellaneous utility functions to be used across the whole project.

model
- Tile.vb - knows its location on the grid, if it is a ship and if it has been shot before
- TileView.vb - The values that are visable for a given tile.
- ShipName.vb - The names of all of the ships in the game
- Ship.vb - contains all the details for a ship
- SeaGridAdapter.vb - Code to display sea tiles instead of ship tiles
- SeaGrid.vb - The grid on which ships are placed
- ResultOfAttack.vb - the result of an attack as an enumerator
- Player.vb - code for the player
- ISeaGrid.vb - read only interface for grid
- Direction.vb - enumerator for the direction of ships
- BattleShipsGame.vb - code for the game
- AttackResult.vb - code to resolve an attack
- AIPlayer.bn - Computer controlled player, inherits from player.vb
- AIOption.vb - enumerator for the choice of difficulty for AI
- AIMediumPlayer.vb - Medium AI Behaviour
- AIHardPlayer.vb - Hard AI Behaviour

*Files not used*
- maven_pro_regular.ttf *not used*
- siren.wav *missing*
- fdFile.png *not used*
- fdFolder.png *not used*
- FileDialog_active.png *not used*
- FileDialog_background.png *not used*
- FileDialog_inactive.png *not used*
- FileDialog_Scroll.png *not used*
- FileDialog_ScrollSamll.png *not used*
- Swinburne.jpg *not used*
- SwinGameAny.png *not used*
- SwingameStart.wav *not used*
- startup.txt *not used*

## Provided Documentation
There are no charts, UML diagrams or word/pdf files provided with the code base as it is. The only "documentation" provided comes in the form of short summary comments in the code. 

Most of the main .vb files provided have a summary at the top of each file which tells you what the file's purpose is, however some files are missing this key description.

## Functional issues and Bugs
* When setting up the ships that you are using, the area you select with your mouse does not click where it is supposed to
* Play button does not work when you are moving the largest ship, this is because it is still moving the ship
* Ship direction buttons do not work
* Notification for ship location that has been located stays notified even though you have replaced the ship
* When you destroy a battle ship, it says "you have destroyed the enemies Pattleship"

## Tool to Convert VB.Net to C#
* There are a few tools to convert VB.Net to C#. Here are some of those: 
1. Telerik Code Converter. It is an online code converter, users can paste the VB.Net code into the site and it will generate a C# code. 

* Link to Site: https://converter.telerik.com/

2. Convert VB.Net to C# from DeveloperFusion. Similar to Telerik Code Converter, it is also an online code converter where users can paste the VB.Net code into the site and it will result in a C# code.

* Link to Site: https://www.developerfusion.com/tools/convert/vb-to-csharp/

3. VB.Net to C# Converter by Tangible Software Solutions. It has a free and paid version. You can insert file to be converted, but the free version only limits the conversion to 100 lines per file. You have to pay $149 a year to get the premium version

* Link to Site: https://www.tangiblesoftwaresolutions.com/product_details/vb-to-csharp-converter.html

4. Code Converter C# to/from VB.Net by IC#Code. It is a Roslyn based extension that is able to be installed in Visual Studio. It is free and fast, which makes it beneficial for this task.

* Link to Site: https://codeconverter.icsharpcode.net/ (This is their online website, but it is also available as an extension in Visual Studio)

We decided to use the Code Converter C# to/from VB.Net since it is free and more efficient than the ones that require you to copy and paste the code online.

# Extension Ideas/New Features
* Adding new functionality to play music when the game is running
* Dynamically change the music when one player is about to win/lose (for example, when they only have 1 ship left)
* Add sound effects whenever a ship is destroyed
* Add sound effects when a button is clicked
* Add sound effects when a player wins/loses a game
* Add more colours to denote the difference between ships/players/viewpoints
* Display the current time in game
* More ships of different sizes
* Larger/smaller grid