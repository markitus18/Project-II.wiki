The central Panel is a rectangle in that's center of the general texture. It has multiple states and functionalities that will be described here.
If there's nothing selected the central panel will be in neutral state.  
**Reference:**   
![Empty central panel](http://i.imgur.com/UHK7mwm.png)  

## Production Queue  
Whenever the player decides to research, create or build something there's a differnt production queue. Depending on the kind of element that's being produced, there will an specific kind of queue.

### 5 Slots
The 5 Slots queue is used when producing units. After the unit in the first slot is finished, the one in the second will move to the first slot and begin it's construction process.   
**Elements**
* 5 slots, one for each unit
* 1 progress bar that indicates the how advanced the generation of a unit is.  
* 1 label that says "Building"   

**Reference:**  
![5 Slot Queue](http://i.imgur.com/Lycgk6v.png)  
**Used by:** Carriers, Reavers, Buildings that produce units


### Single   
This kind of queue creates one element at a time.   
**Elements**
* 1 Slot  
* 1 Progress Bar
* 1 label that says "Building"    
  
**Reference:**  
![Single Queue](http://i.imgur.com/WWa3bzi.png)  
**Used by:** Probes when summoning a building, Buildings that research upgrades, Archons(if they are created using two high templars)

## Entity informer
Whenever the player clicks on an entity (unit or building), no matter if enemy or allied, the central panel will set to Entity informer mode, showing some information about the selected entity.   
**Information shown**
* Entity name.
* Health Points (Green).  
* Shield levels (White) (if it has them).  
* Energy levels (Purple) (if it has them).  
* Amount of kills (only in units).
* [Entity Wireframe](https://github.com/markitus18/Project-II/wiki/Central-Panel#entity-wireframe)   
* **TODO!! How is this thing called?** Entity Upgrades and it's levels.   
**Reference:**  
![Entity informer](http://i.imgur.com/Y6Niknb.png)  

### Entity Wireframe
When you select an entity, a wireframe of it will be displayed on the central panel depending on it's health. This allows the player to know the state of it's units with a quick look. This feature will be implemented at the end of the development process, if we have time, because it's not a core feature.  
The wireframe is displayed too in enemy/neutral entities.

### Multiple selection
When the player selects multiple units, the central panel will display the wireframe of each one of them.  
![Multiple Selection Reference](http://i.imgur.com/PidpEHJ.png)