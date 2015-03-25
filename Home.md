Welcome to the World wiki!

Here I will be posting all the methods the world uses so you don't have shuffle through my spaghetti code to find what you want.

These will more than likely be utterly useless to you unless you are coding the #main.  
  
Things needed to get the world going:  
- currentLocation (Just set to 0 in the #main)
- initialize the world, which is 'World'. I.e: assignment = World(currentLocation)
 
  
Movement methods for the world:  
- .movePlayer#(currentLocation)  
This method will check if the player can return currentLocation of the player to that direction (#), a direction being N, E, S, or W. Standing for the cardinal directions.  
I.e: want to move north, assignment.movePlayerN(currentLocation) will move the player up 1 sqaure.
 
Retrieve surrounding descriptions:  
- .getSurroundings(currentLocation)
This method will return a string of the surrounding squares of the player.