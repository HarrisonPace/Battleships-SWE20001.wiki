List of files:

	Src/
		DeploymentController - The DeploymentController controls the players actions during the deployment phase.
		DiscoveryController - The battle phase is handled by the DiscoveryController (i.e attacking a location clicked)
		EndingGameController - The EndingGameController is responsible for managing the interactions at the end of a game.
		GameController - The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.
		GameLogic - Main window, runs game.
		GameResources - Loads resources into game. //Check all resources are loaded.
		GameState - The GameStates represents the state of the Battleships gameplay. This is used to control the actions and view displayed to the player.(i.e Viewing main menu, etc)
		HighScoreController - Controls displaying and collecting high score data(to and from file)
		MenuController - The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
		UtilityFunctions - This includes a number of utility methods for drawing and interacting with the Mouse (eg. MouseInRectangle)

	Model/
		AIHardPlayer
		AIMediumPlayer
		AIOption
		AIPlayer
		AttackResult
		BattleShipsGame
		Direction
		ISeadGrid
		Player
		ResultOfAttack
		SeaGrid
		SeaGridAdapter
		Ship
		ShipName
		Tile
		TileView