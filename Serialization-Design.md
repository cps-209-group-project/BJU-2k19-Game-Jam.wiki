# General
Saved game files will be set in the GameSave folder, and the player can enter a string to determine the name of the file. Example file name: "leveltwo.txt". The player can choose which save they would like to load based on the name of the file.

The file itself will contain several lines. Each level of serialization uses different separators to make splitting the items easier during Deserialization (and easier to comprehend as well).
The GameController is the uppermost level of the serialization and contains Points, Notes, Player, and Level, which are all separated by new lines. These first-level components are separated from their values or from second-level components (Lives, PosX, PosY, ImgPath, etc) by a colon, :. Second-level components are separated from their values with a =.


Example save file contents:
Points:52

Notes:99

Player:Lives=3,PosX=20,PosY=20,ImgPath=p2.png

Level:Difficulty=EASY,NoteObjective=90

GameObjects:

Speed=3,PosX=20,PosY=20,ImgPath=o1.png

Speed=2,PosX=5,PosY=10,ImgPath=o2.png

# Links:

Save/Load Methods: [Link](https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/Game%20Model/GameController.cs)
 
Serialize Tests: [Link](https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/Game%20Model/GameControllerTest.cs)

Test Save File: [Link](https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/GameSaves/test.txt)