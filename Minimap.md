* El botó que hi ha sobre el minimapa  

##Features   
* On the section the camera is displaying will appear on the minimap as a white rectangle.  

* The minimap is syncronized with [[Fog of War]].  

* The minimap renders a small representation of the observable world, that can be disabled by pressing the TAB key.

* The minimap displays reprentations of all entities from all the different factions and map resources as well. 
  (see Colors)  

* The player can move the camera using the minimap by:
    - Placing the mouse where you want to move the camera, inside the minimap and Left-click.  

    - The camera will "teleport" to the corresponding position in the world  
      (Preferably the center of the camera will be at the clicked position).  
  
  Also the player can move the camera by mantaining the right mouse button clicked and moving the mouse, this should       
  create a non smooth camera movement because the camera will teleport tile by tile.
   
* The player can command units to do an order to a certain location by:  
    - Select the unit and an action.  
    - Move the mouse to the minimap position you want to go and Right-click.  
    - The unit(s) will attempt to do the action in the desired position.  

### Colors
* Player: Green
* Enemies: Red
* Mineral fields and Vespene gas geysers: Light Blue  
  
### **Reference**  
![Minimap Reference](http://i.imgur.com/lq2e1vu.png)  

### Developer notes
* If we are good on time we'll try to create an algorith that generates the minimap topography texture individually, if that was not possible we would manually create a texture for each map.