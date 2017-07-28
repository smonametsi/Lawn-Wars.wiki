## Table of Contents
 ## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)

---

### Game Design

#### Objective
The objective of this game is to stay off of the ground by laying bombs on the floor and hoping off of enemies to see how far you can go. 

#### Gameplay Mechanics
Marty (character) will be given an impulse every time he hits a neighbor and when the player drops a bomb. 

#### Level Design
There will only be one level. On the one stage the character will be going through an endless scroller filled with enemies that come in randomly. The player will also be given three bombs as "lives". The game will not end until the play touches the floor.  

[Back to top ^](#)

---

### Technical

#### Scenes
* Game launch (plat button)
#### Controls/Input
Tap to leave bombs on the floor and to keep off of the ground/ or play to fly away from the ground 

#### Classes/SKS
* Classes
  * gamescene.swift
  * powerups(?)
  * physicscontactdelegate
  * neighbors (multiple files)
  * gameviewcontroller
* SKS
  *Characters
  *Opponents/Neighbors
  *gamescene
  *actions 
   

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
Setting up the characters 
* This is the week where we connect all of the character and have the sprites if not most of them because the scene should be done and connected as well.

*Prototype--> 30- 45 minutes (headstart on)
*Conversation with instructor-->20 minutes(?)
~*Feedback and which format I should go with--> 10 minutes~
~*Character and scene (very basic) implementation and connection--> 30 minutes~
~*Character movements (code)---> 40-60 minutes~
~*Antagonist (very basic) and connections--> 30- 40 minutes~
*Searching for packs --> 30 minutes 
~*Planning for goal and how I to go about that--> 30 minutes~
~*Starting impulse--> 30 minutes~  
~*Collisions with enemies--> 60 minutes~

~*Gravity --> 60 minutes~ 







*Polish --> 3 hours 
           

#### Week 2
Finish connecting the sprites if you haven't
* This should be the week where you begin to work on the character mechanics via code. The beginning of the week can be given to connections but you must begin with the movements and methods (didmove, touches, etc)

Monday 
*Randomization of neighbors--> 60 more minutes
*Impulse given from neighbor--> 30 minutes- 60 minutes
*Velocity Mechanics (gyroscope)--> 60 minutes- 120 minutes 

Tuesday
*Velocity and Acceleration mechanics continuation--> 120 minutes 
*Tilt function of the game--> 60 minutes
*Game state controls (for the main menu)--> 60 minutes(?)

Wednesday
*Collision/ contact with the ground---> 60 minutes- 90 minutes
*End state for the game---> 120 minutes
*Start button implementation---> 30 minutes - 60 minutes

Thursday
*Solidifying the core mechanics---> 60 minutes
*Bringing back and properly connecting the ledge---> 60 minutes
*Scroll aspects work properly---> 60 minutes- 90 minutes

#### Week 3
* This should be doled out to finishing the methods. You should know exactly what you want you MVP to do (because you know what you can and can't do up to this point). Hopefully you also have the randomizers and other things that bring the game to life working. You will then have the functions and can start animations, that make the game pretty. I understand that this is a lot of work so maybe you will want to pace yourself with this. 

Monday 
*Finish cleaning any of the bugs that I might have missed Friday--> 120 minutes
*Start the scoring system--> 180 minutes 
     * Add a goal to the top of the neighbors--> 30 minutes 
     * Connect the goal to the top of the neighbors--> 45 minutes 
     * Add the text node and connect it--> 60 minutes

Tuesday 
*Working to add the other scoring methods 4+ hours
    *This includes the distances and everything else

Wednesday
* Continue to work on the the Mechanics on the spawn timer and the randomization of the box timers--> 2 hours
* Begin to work on the restart button and the end states of the game--> 2+ hours

Thursday 
* Continue making sure the states work (collisions should be fine by this point) --> 60 minutes 
* Start trying to make the game a real challenge (no power ups though) ---> 180 minutes 
      * This includes the randomization of impulses and spawn timers (proportions) --> 120 minutes 
      * Add a bird to the obstaclelayer so that there is something to look for in the sky --> 60 minutes


#### Week 4
* Finally you want to make sure that everything is up and running. Your MVP doesn't have to be pretty but it should be running so you have something to push to the market (something to show for it). Animations can be optional unless they are movements.