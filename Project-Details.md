# Project Details
## File structure
src
- DeploymentController.vb - controls the players actions during the deployment phase.
- DiscoveryController - Handles the battle phase
- EndingGameControllervb - is responsible for managing the interactions at the end of a game.
- GameController.vb - responsible for controlling the game, managing user input, and displaying the current state of the game.
- GameLogic.vb - responsible for the default game loop

model
- Tile.vb

** Files not used **
-
-
-
## Functional issues 

## Coding standards
* All methods are PascalCase
Example: public static void HandleDiscoveryInput();

* All variables, fields, and parameters are camelCase
Example: Point2d mouse, int row, int col;

* All constants are UPPER_CASE
Example: const int SCORES_LEFT = 172;

* Give summary for what does the code do in comments and why is it there


## New features