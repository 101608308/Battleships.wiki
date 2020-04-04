# Goshen's section of lists of files

## **/src folder**. This holds the source files of the game.

- **DeploymentController.vb**  This controller controls the player's actions during the deployment phase
- **DiscoveryController.vb** This handles input during the discovery phase of the game. (handles the battle phase)
- **EndingGameController.vb** This manages interactions at the end of a game. Draws the game screen and win/lose state.
- **GameController.vb** This controls the game; managing user input, displays the current state of the game.
- **GameLogic.vb** This is a module that opens the graphics window for the game, and loops until it's been told to close
- **GameResources.vb** This class stores all of the Game Media Resources. (eg. fonts, image graphics, buttons, sounds, music)
- **GameState.vb** This represents the state of the Battleships gameplay. This is used to control the actions and view displayed to the player.
- **HighScoreController.vb** This controls displaying and collecting highscore data, and can save scores to a file.
- **MenuController.vb** This handles the drawing and user interactions from the menus ingame.(main menu, game menu and settings)

### **/src/Model folder**. This contains all the models of everything you see in the game.
- **AIHardPlayer.vb** The code for the Hard AI player.
- **AIMediumPlayer.vb** The code for the Medium AI player.
- **AIOption.vb** The enum for the different difficulty levels for AI.
- **AIPlayer.vb** A type of player. Inherits from Player. This code simulates a human player's actions.
- **AttackResult.vb** Gives the result after attack (miss/hit- what ship if applicable).
- **BattleShipsGame.vb** This adds the two players to the game, ensuring that both players have all their ships deployed before starting. Also allows players to shoot and swap turns. It will also check if any players are destroyed.
- **Direction.vb** 
- **ISeaGrid.vb**
- **Player.vb**
- **ResultOfAttack.vb**
- **SeaGrid.vb**
- **SeaGridAdapter.vb**
- **Ship.vb**
- **ShipName.vb**
- **Tile.vb**
- **TileView.vb**