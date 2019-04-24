# General
Saved game files will be set in the GameSaves folder, and the player can enter a string to determine the name of the file. Example file name: "leveltwo.txt". The player can choose which save they would like to load based on the name of the file.

The file itself will contain several lines. Each level of serialization uses different separators to make splitting the items easier during Deserialization (and easier to comprehend as well).
The GameController is the uppermost level of the serialization and contains Points, Notes, Player, and Level, which are all separated by new lines. These first-level components are separated from their values or from second-level components (Lives, PosX, PosY, ImgPath, etc) by a colon, :. Second-level components are separated from their values with a =.


Example save file contents:

Points:220

Notes:0

Player:Lives=2,PosX=200,PosY=50,State=running,JumpCeiling1=200,JumpCeiling2=240,ImgPath=Dr. Schaub.png

Level:Difficulty=MEDIUM,Minutes=0,Seconds=24,NoteObjective=20,LevelName=andante

GameObjects:

Speed=4,PosX=4184,PosY=91,ImgPath=flat-1.png.png

Speed=4,PosX=10575,PosY=144,ImgPath=quarterNote-1.png.png

# Links:

Save/Load Methods: [Link](https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/Game%20Model/GameController.cs)
 
Serialize Tests: [Link](https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/Game%20Model/GameControllerTest.cs)

Test Save File: [Link](https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/GameSaves/test.txt)