Welcome to the World wiki!

Here I will be posting all the methods the world uses so you don't have shuffle through my spaghetti code to find what you want.

These will more than likely be utterly useless to you unless you are coding the #main.  
  
Also please note I have included simple UI's just for testing purposes inside the DungeonWorld.py, and TheWorld.py, so you may need to remove them if you wish to create your own #main.  
  
---------
Things needed to get the world going:  
- currentLocation (Just set to 0 in the #main) This is the current square the player is in.
- To initialize the world, which is 'World'. Ex: TheWorld = World()  
**I'll be using this as the example from here forward.**
- DungeonWorld.py must be in the same directory, along with dungeon1.txt
  
Movement methods for the world:  
These movement methods are used by redefining currentLocation like so:
  currentLocation = TheWorld.movePlayerE(currentLocation)
- .movePlayer#(currentLocation)  
This method will check if the player can move  your currentLocation of the player to that direction (#), a direction being N, E, S, or W, then if it passes it will move one square equivalent of movement. Beware if it fails the check it will return currentLocation UNCHANGED.  
Ex: want to move north, TheWorld.movePlayerN(currentLocation) will move the player up 1 square.
 
Retrieve surrounding descriptions:  
- .getSurroundings(currentLocation)  
This method will return a string of the available surrounding squares, meaning it will not show north if you cannot move north. I don't feel like typing out what it looks like so just try it for yourself.  
  
- .returnBiome(currentLocation)  
This method will return an integer **corresponding to the type of biome the player is inside**.  
The list follows as:  
0 : "Impassable"  
1 : "Urban"  
2 : "Aquatic"  
3 : "Marsh"  
4 : "Desert"  
5 : "Mountains"  
6 : "Hills"  
7 : "Forest"  
8 : "Plains"  
9 : "Dungeon"  
  
--
- The map is a list of objects, using index as the order of the squares from 0 to 35. It can be accessed by using TheWorld.map[index of square].  
- You are able to print a square and it will give you all of its characteristics such as biome type, description, it's form, if it is a room, if its the final square, and if it has a door. Ex: print(TheWorld.map[Square#])  
 
Dungeon Methods:  
Same as the world, the dungeon needs the integer currentLocation to run, and dungeon1.txt and dungeon2.txt. The function to call to initiate a dungeon is dunWorld(). Beware the dungeons follow the two on the whiteboard, you will more than likely get lost if you do not use it.  
  
Each dungeon requires its own special spawn point, to retrieve this you must use the line **currentLocation = dunWorld.spawnLocation**  
  
  
- It uses the same movement methods as the world (.movePlayer#(currentLocation)), except checks if the square in question is allowed to exit in that way. If it passes, it moves, if it fails, it returns currentLocation UNCHANGED, just like the world.
- I am working on adding more methods for the dungeon, like retrieving exits for a square, doors, rooms, etc.  
- Doors will be randomly generated on rooms, some rooms will have doors, some rooms will not.   
- returnDoor(currentLocation)  
Use this method to get a 2 item list if the room has a door and if that door is locked.  [This value being if there is a door, This value if it is locked] all squares will be defaulted to locked just for clarity so you must check if there is a door first before you check if it is locked. If the value from the method is [1,1] that means there is a door, and it is locked. [0,1] means there is no door. [1,0] means there is a door, and it is unlocked.  
**Remember, all squares default to locked.**  
- unlockDoor(currentLocation)  
This method will unlock the door in the current position of the player. But the door will still be present, just unlocked.