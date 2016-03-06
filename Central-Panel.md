- Production Queue  
    - Reference needed!
- Entity informer 
      - Entity Stats + Wireframe
      - Entity improvements

The central Panel in the general texture has multiple states and functionalities which will be described here.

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