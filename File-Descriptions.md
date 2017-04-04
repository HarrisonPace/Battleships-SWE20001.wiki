List of files:

	Src/

		DeploymentController - The DeploymentController controls the players actions during the deployment phase.
		DiscoveryController - The battle phase is handled by the DiscoveryController (i.e attacking a location clicked)
		EndingGameController - The EndingGameController is responsible for managing the interactions at the end of a game.
		GameController - The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.
		GameLogic - Main window, runs game.
		GameResources - Loads resources into game.
		GameState - The GameStates represents the state of the Battleships gameplay. This is used to control the actions and view displayed to the player.(i.e Viewing main menu, etc)
		HighScoreController - Controls displaying and collecting high score data(to and from file)
		MenuController - The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
		UtilityFunctions - This includes a number of utility methods for drawing and interacting with the Mouse (eg. MouseInRectangle)

	Model/

		AIHardPlayer -  AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.
		AIMediumPlayer -The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship
		AIOption -The different AI levels.
		AIPlayer - The AIPlayer is a type of player. It can readonly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
		AttackResult - AttackResult gives the result after a shot has been made.
		BattleShipsGame - The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
		Direction - The direction the ship can be oriented.
		ISeadGrid - The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
		Player - Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.
		ResultOfAttack - The result of an attack.
		SeaGrid - The SeaGrid is the grid upon which the ships are deployed.
		SeaGridAdapter -  The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
		Ship - A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
		ShipName - The names of all of the ships in the game
		Tile - Tile knows its location on the grid, if it is a ship and if it has been shot before
		TileView - The values that are visable for a given tile.
Resources/

         animations
            splash.txt - This animation file contains the splash and explosion animation 
            startup.txt - This animation file contains the SwinGame splash screen animation. 

         bundles
            FileDialog.txt
            splash.txt - This loads all of the resourced used by the splash screen
         fonts - Fonts used for different assets
           arial.ttf
           cour.ttf
           ffaces.ttf
           maven_pro_regular.ttf
         images - Images used for various assets I.e ships or main menu.
            deploy.jpg
            deploy_button_hi.png
            deploy_button_horiz.png
            deploy_button_vert.png
            deploy_button_play.png
            deploy_button_randomize.png
            discover.png
            explosion.png
            fdFile.png
            fdFolder.png
            FileDialog_Active.png
            FileDialog_Background.png
            FileDialog_Inactive.png
            FileDialog_Scroll.png
            FileDialog_ScrollSmall.png
            Loader_empty.png
            Loader_full.png
            main_page.jpg
            ship_deploy_horiz_1.png
            ship_deploy_horiz_2.png
            ship_deploy_horiz_3.png
            ship_deploy_horiz_4.png
            ship_deploy_horiz_5.png
            ship_deploy_vert_1.png
            ship_deploy_vert_2.png
            ship_deploy_vert_3.png
            ship_deploy_vert_4.png
            ship_deploy_vert_5.png
            swinburne.jpg
            SplashBack.png
            swingameani.png
            SwinGameAni.jpg
            splash.png
            
         panels
            FileDialog.txt - Load bitmaps for the panel/loads Fonts for labels before creating panels.
         sounds - Sounds used for interactions
            error.wav
            hit.wav
            horrordrone.wav
            lose.wav
            sink.wav
            SwinGameStart.ogg
            SwinGameStart.wav
            watershot.wav
            winner.wav
         highscore.txt - Text file used to store highscore data.
         swingame.icns
         swingame.ico - Game window Icon.

Files not being used:

        Maven_pro_regular.ttf
        FileDialog_*.png - I.e FileDialog_Active.png,etc
        siren.wav - missing