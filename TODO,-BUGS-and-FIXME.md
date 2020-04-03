Bugs were identified in the code and the following data below displays all the TODO, BUGS and FIXME that needs to be worked on to improve the game.

BUGS (that are currently commented out code requiring attention)

***

**DeploymentController.vb**
* Line 118 `'SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)`        
* Line 119 `'SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)`
* Line 122 `'SwinGame.DrawText("U/D", Color.White, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)`
* Line 123 `'SwinGame.DrawText("L/R", Color.Gray, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)`
* Line 133 `'SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)`
* Line 134 `'Else`
* Line 135 `'SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)`
* Line 138 `'SwinGame.DrawRectangle(Color.Black, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)`
* Line 139 `'SwinGame.DrawText(sn.ToString(), Color.Black, GameFont("Courier"), SHIPS_LEFT + TEXT_OFFSET, SHIPS_TOP + i * SHIPS_HEIGHT)`
* Line 146 `'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT)`
* Line 147 `'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP)`

***

**GameController.vb**
* Line 84 `'AddHandler _human.PlayerGrid.Changed, AddressOf GridChanged`
* Line 96 `'RemoveHandler _human.PlayerGrid.Changed, AddressOf GridChanged`

***

**MenuController.vb**
* Line 117 `'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50)`
* Line 127 `'SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50)`
* Line 140 `'SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50)`
* Line 175 `'SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)`

***

**UtilityFunctions.vb**
* Line 101 `'SwinGame.FillRectangle(Color.Blue, left, top, width, height)`
* Line 121 `'If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP`

