# Specifications

## Game
_A miner called Rockford is in a mine and searching for diamonds.
He can dig dirt and move rocks._

### Components

#### The miner
* name : Rockford 
* Life: one
***
Constrains:
* Dirt
* Walls
***

Movement: 
* Up.
* Left.
* Right.
* Down.
***
Actions:
* Dig
* Push rocks only left and right
* Pickup diamonds
***

#### Rocks
Constrains:
* Gravity
* Dirt
* Walls
***
Movement: 
* Left
* Right
* Down
***
Actions:
* Kill entity under it
* Create diamond when fall on monster
*** 

#### Diamonds
Constrains:
* Gravity
* Dirt
* Walls
***
Movement: 
* Down
***
#### Monsters
Life: one
***
Constrains:
* Dirt
* Walls
***
Movement:
* Up
* Left
* Right
* Down
***
Actions: 
* Kill player
***

## Interfaces
_Map full screen with ROCKFORD and HUD. The camera follows ROCKFORD._

### HUD
* Number of diamonds left
* Time remaining
* Score: relation between time, diamonds and monsters killed
***

