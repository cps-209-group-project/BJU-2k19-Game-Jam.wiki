![](https://imgur.com/h75fCJl.png)
## GameController
Holds instance to Level.
- isGameOver : a bool variable that checks if the game is in progress.
- isCheatEnabled : a bool variable that checks if the cheat mode is enabled.
- Level : the world object that controls each level.
- Player : holds an instance to the Player.
- Points : Holds the points achieved during the game.
- Notes : Holds the notes picked up during the game.
- easyImages : Holds the list of images used in the easy difficulty
- mediumImages : Holds the list of images used in the medium difficulty
- hardImages : Holds the list of images used in the hard difficulty
- insaneImages : Holds the list of images used in the insane difficulty
- rand : Holds an instance of the Random class.
- Save() : Method used to save the game which calls the Serialize method.
- Load() : Method used to load the game which calls the Deserialize method.
- Serialize() : Method used to turn the properties and components of GameController into a string.
- Deserialize() : Method used to convert the string of properties and components of GameController back into actual values which are reassigned to their properties.
- CreateLevel() : Method called by the specific level creation methods to build the base of the level
- PrestoLevel() : Method that calls CreateLevel() and names the level "presto"
- AllegroLevel() : Method that calls CreateLevel() and names the level "allegro"
- ModeratoLevel() : Method that calls CreateLevel() and names the level "moderato"
- AndanteLevel() : Method that calls CreateLevel() and names the level "andante"
- LargoLevel() : Method that calls CreateLevel() and names the level "largo"
- DetermineDifficulty() : Method used to change the properties of the Game based on the difficulty.

## Level
- GameObjs : Holds a list of the game objects currently in the level.
- Note Objective : The number of required notes for each level.
- Difficulty : The difficulty (enum)
- Min : Variable for the minutes of the timer (helps with serialization)
- Seconds : Variable for the seconds of the timer (helps with serialization)
- Serialize() : The serialize method for Level
- Deserialize() : The deserialize method for level

## Player
Holds key events that set the bool "isJumping" to true.
- imgPath : The image path for the player
- isJumping : A bool to hold whether the player is jumping or not.
- jumpceiling1 : Holds the value that determines how high the first jump is.
- jumpceiling2 : Holds the value that determines how high the second jump is.
- Lives : Holds the current lives of the player.
- PosX : Holds the player's current X position.
- PosY : Holds the player's current Y position.
- State : Holds the current state of the player.
- Serialize() : The serialize method for Player.
- Deserialize() : The deserialize method for Player.
- KeyIsDown() : Handles the key down press and acts accordingly.


## GameObject
A abstract class that every game object inherits from.
- ImgPath : Holds the path to the object image.
- PosX : Holds the x-coord position of the object on the screen.
- PosY : Holds the y-coord position of the object on the screen.
- Speed : holds the speed of the object.
- Serialize() : The serialize method for GameObject.
- Deserialize() : The deserialize method for GameObject.