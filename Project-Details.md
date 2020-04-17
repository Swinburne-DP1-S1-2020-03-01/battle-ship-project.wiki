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

## Functional issues 
## Bugs
* When setting up the ships that you are using, the area you select with your mouse does not click where it is supposed to
* play button does not work when you are moving the largest ship, this is because it is still moving the ship
* Ship direction buttons do not work
* notification for ship location that has been located stays notified even though you have replaced the ship
* When you destroy a battle ship, it says "you have destroyed the enemies Pattleship"
## Coding standards
* Give summary for what does the code do in comments and why is it there
### Naming standards
This naming convention is adopted from [ktaranov / naming-convention](https://github.com/ktaranov/naming-convention/blob/master/C%23%20Coding%20Standards%20and%20Naming%20Conventions.md)
| Object Name               | Notation   | Length | Plural | Prefix | Suffix | Abbreviation |
|:--------------------------|:-----------|-------:|:-------|:-------|:-------|:-------------|
| Class name                | PascalCase |    128 | No     | No     | Yes    | No           |
| Constructor name          | PascalCase |    128 | No     | No     | Yes    | No           |
| Method name               | PascalCase |    128 | Yes    | No     | No     | No           |
| Method arguments          | camelCase  |    128 | Yes    | No     | No     | Yes          |
| Local variables           | camelCase  |     50 | Yes    | No     | No     | Yes          |
| Constants name            | PascalCase |     50 | No     | No     | No     | No           |
| Field name                | camelCase  |     50 | Yes    | No     | No     | Yes          |
| Properties name           | PascalCase |     50 | Yes    | No     | No     | Yes          |
| Delegate name             | PascalCase |    128 | No     | No     | Yes    | Yes          |
| Enum type name            | PascalCase |    128 | Yes    | No     | No     | No           |

### Layout Conventions
- Use the default Code Editor settings (smart indenting, four-character indents, tabs saved as spaces).
- Write only one statement per line.
- Write only one declaration per line.
- If continuation lines are not indented automatically, indent them one tab stop (four spaces).
- Add at least one blank line between method definitions and property definitions.
- Use parentheses to make clauses in an expression apparent, as shown in the following code.
```
if ((val1 > val2) && (val1 > val3))
{
    // Take appropriate action.
}
```
### Commenting Conventions
* Place the comment on a separate line, not at the end of a line of code.
* Begin comment text with an uppercase letter.
* End comment text with a period.
* Insert one space between the comment delimiter (//) and the comment text, as shown in the following example.
```
// The following declaration creates a query. It does not run
// the query.
```

### Language Guidelines
#### String Data Type
- Use **string interpolation** to concantenate short strings, as shown in the following code.
```
string displayName = $"{nameList[n].LastName}, {nameList[n].FirstName}";
```
- To append strings in loops, especially when you are working with large amounts of text, use a StringBuilder object.
```
var phrase = "lalalalalalalalalalalalalalalalalalalalalalalalalalalalalala";
var manyPhrases = new StringBuilder();
for (var i = 0; i < 10000; i++)
{
    manyPhrases.Append(phrase);
}
//Console.WriteLine("tra" + manyPhrases);
```
#### Implicitly Typed Local Variables
- Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important.
- Do not use var when the type is not apparent from the right side of the assignment.
- Do not rely on the variable name to specify the type of the variable. It might not be correct.
- Avoid the use of var in place of dynamic.
- Use implicit typing to determine the type of the loop variable in for loops.
```
var phrase = "lalalalalalalalalalalalalalalalalalalalalalalalalalalalalala";
var manyPhrases = new StringBuilder();
for (var i = 0; i < 10000; i++)
{
    manyPhrases.Append(phrase);
}
//Console.WriteLine("tra" + manyPhrases);
```
- Do not use implicit typing to determine the type of the loop variable in foreach loops.

The following example uses explicit typing in a foreach statement.

## Tool to Convert VB.Net to C#
* We are using Code Converter C# to/from VB.Net. It is a Roslyn based extension that is able to be installed in Visual Studio. It is free and fast, which makes it beneficial for this task.

# Extension Ideas/New Features
* Adding new functionality to play music when the game is running
* Dynamically change the music when one player is about to win/lose (for example, when they only have 1 ship left)
* Add sound effects whenever a ship is destroyed
* 1 more idea (or 4)
*
*
*