# General
Saved game files will be set in the GameSave folder, and the current time (format as "hh-mm-ss") will determine the name of the file. Example file name: "22-59-21.txt". The player can choose which save they would like to load based on the name of the file (the time).

The file itself will contain one line, with the objects being separated by colons. The properties of the objects are separated by commas.

Essentially, the format for a single object is this: {Object,property,property,property}.

Example save file contents: Sharp,5,30,133,240:HalfNote,200,250,0.

# Links:

Save/Load Methods: [https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/Game%20Model/GameController.cs](https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/Game%20Model/GameController.cs)
 
Serialize Tests: [https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/Game%20Model/GameControllerTest.cs](https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/Game%20Model/GameControllerTest.cs)

Test Save File: [https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/GameSaves/13-27-15.txt](https://github.com/cps-209-group-project/BJU-2k19-Game-Jam/blob/master/Symphony%20Sprint/GameSaves/13-27-15.txt)