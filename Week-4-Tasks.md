# Create list of all files and what each file is for
## File List: 
		- README.md
		○ Gives a description of what these files are for, the computer requirements to run the software and clear instruction as to how to run the software. 
	- Out.log 
		○ A log file containing what was ignored, assembled, version, compiled program output location, errors, warnings, if the compilation was successful and the time taken to compile 
	- Build.sh
		○ Used to build the program from command line 
	- Run.sh
		○ Used to run the program from command line 
	- .gitignore
		○ specifies intentionally untracked files that Git should ignore. 
	- Src folder 
		○ Contains all the relevant source file made up of function and methods used within the Battleship VB.net project which are called and executed as required. 
	- DeploymentController
		○ Controls player actions during deployment phase
	- DiscoveryController 
		○ Hnadles battle phase 
	- EndingGameController
		○ Manages interactions at end of game
	- GameController
		○ Controls the game,  managing user input, display current state of game
	- GameLogic
		○ Opens graphics window
		○ Loads resources
		○ Loops
		○ Free resources and close audio to end program 
	- GameResources
		○ Loads all relevant resources as needed into the game 
	- GameState 
		○ Represent the state of the battleships gameplay 
		○ Used to control the actions and view displayed to player 
	- HighScoreController
		○ Controls displaying and collecting high score data 
	- Menu Controller 
		○ Handles drawing and user interactiosn from menus in game. 
	- AIHardPlayer
		AIHardPlayer is a type of player. This AI will know directions of shipswhen it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.
	- AIMediumPlayer
		○ The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship
	- AI Options
		○ Different levels of AI
	- AIPlayer
		○ The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
	- Resources folder
		○ Contains all animations, fonts, images, panels, sounds a .txt to save high scores to. 
These are all required to make allow Battleship game function correctly.  


##List of extensions, new ideas and features to be added in the future

- Resizable window
- Colour-blind mode
- Co-op
- Bigger font
- Greater variety of sounds, explosions, shots missed, 
- Improved UI for placing ships
- Exit button displayed on play screen
- More animations

## Functional Issues
-	There are no instructions as to how to play the game
-	The GUI once the game has started has no labels for any buttons 
-	When clicking to place a ship on the board, the position of the click does not match where the ship will    actually be placed. Instead it is placed at a random spot on the grid. 
-	The comment telling the player of a ship exiting in a particular position on the board output incorrectly 
-	No quit button on game GUI
-       Clicking the left and right buttons on the ship placement screen doesn't correctly move the ship left or right.
-       Ships will disappear off the screen when attempting to move it to an illegal position (such as on top of another ship/not enough room)
-      Cannot rotate ships after they're placed
-      Randomly generating ships creates incorrect error messages of ship placement
-      No coordinate system to help the user
-      Highscores don't save to the leaderboard

## List of redundant files
-	deploy_button_hl
-	FileDialog_Active
-	FileDialog_Background
-	FileDialog_Inactive
-	FileDialog_Scroll
-	FileDialog_ScrollSmall
-	loader_empty
-	loader_full
