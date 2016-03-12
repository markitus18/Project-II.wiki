Our stabilization will have different parts depending on which moment of the development we are:

  -  Production: 
     When someone finds a bug, it will be send to the issues section of github formatted like a Repro Case. 

  -  Alpha:
     During all the testings, we will report the bugs with a Repro Case to the QA Lead.   
     He'll organise and distribute the bugs to whom may be able to fix it.
     We will do at least 8 internal testings and 3 external.

  -  Each testing will have at least 45 minutes of duration.

This will be our QA Workflow during the Alpha:
![](https://scontent-mad1-1.xx.fbcdn.net/hphotos-xfl1/t31.0-8/10661662_1047777865265802_150545991452919978_o.jpg)

##Repro Case Distribution:
  -  A little description
  -  Class: **[[Critical]]**, **[[Major]]** or **[[Minor]]**.
  -  Type: Crash/Hang, Gameplay, Functionality, Game Controls, Collision, A.I., Camera, Graphics, Text
     Sound Effects, Music, Dialogue, Network, Frame Rate, Consumer Ratings and Peripherals.
  -  Frequency (In percentage)
  -  Steps to produce
  -  Results
  -  Additional info

###Repro Case Example:
[Structure] Pylon costs incorrect amount of **[[Mineral]]**

Class: Major   
Type: Gameplay   
Frequency: 100%   

**STEPS TO REPRODUCE:**   
1. In a game using the Protoss.   
2. User builds a **[[Pylon]]**.   
3. Observes the amount of Mineral wasted.   

**RESULTS:**   
The Pylon wastes 50 Mineral when it says it wastes 100 Mineral.   

**ADDITIONAL INFO:**   
This issue does not occur in Capture the Flag mode.   
