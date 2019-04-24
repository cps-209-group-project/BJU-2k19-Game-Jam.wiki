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

## Player
Holds key events that set the bool "isJumping" to true.
- isJumping : a bool to hold the state of the player.

## GameObject
A abstract class that every game object inherits from.
- ImgPath : Holds the path to the object image.
- PosX : holds the x-coord position of the object on the screen.
- PosY : holds the y-coord position of the object on the screen.
- Speed : holds the speed of the object.

### Sharp
Inherits the properties from GameObject.
- Damage : the damage value given when this enemy is hit.

### Flat
Inherits the properties from GameObject.
- Damage : the damage value given when this enemy is hit.
### WholeNote
Inherits from Game Object
- Points : the point value given when this note is collected.

### EighthNote
Inherits from Game Object
- Points : the point value given when this note is collected.

### HalfNote
Inherits from Game Object
- Points : the point value given when this note is collected.

### QuarterNote
Inherits from Game Object
- Points : the point value given when this note is collected.