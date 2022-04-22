# Fishing system
### Lures
* Description:
  Lures are used for fishing, and can greatly increase the chance of luring specific species of fishes.

Information subject to change


![Fishing Lures](https://user-images.githubusercontent.com/84751545/164681900-32c72938-67a6-4353-8a98-8508e44448dd.PNG)

### Fishing mechanic

* Each lure gives a percentage chance of finding specific types of fishes

![image](https://user-images.githubusercontent.com/84751545/164683682-13202d52-7871-4a9b-ae40-ea80e6360aaf.png)
![Types of fish (2)](https://user-images.githubusercontent.com/84751545/164683919-c344cc9a-8eb0-439c-aaea-69b0682f0179.PNG)
![Types of fish (3)](https://user-images.githubusercontent.com/84751545/164684102-6426f0f6-7226-4f1c-b1b9-ce0bff212796.PNG)

### Three splash state
* The three splash states indicate the status of the hook in the water. The states include: idle, active, and nibble.
* Idle state indicates that there are no fishes nearby or no fishes are attracted to the lure, this visually represented by a consistent slow and low rippling of waves around the hook.
* Active state indicates that there are fishes nearby and one or more fishes are attracted to the lure. This is visually represented by the bobbing up and down of the hook on the water’s surface, alongside a consistent medium rippling of waves circling the hook.
* Nibble state indicates that a fish has been caught on the hook, and is ready to be caught. This state is visually represented by the fast consistency of large splashes on the water’s surface.

![Splash Mechanic](https://user-images.githubusercontent.com/84751545/164701431-56f91a85-31e0-4a58-9851-66c625145ea7.png)


### Items 

* Can be used to uncover special dialogue, and advance the narrative.

![Items](https://user-images.githubusercontent.com/84751545/164694278-effeac23-3dd1-46b8-83b9-9b2e20c1a1fc.PNG)
![Items (2)](https://user-images.githubusercontent.com/84751545/164695222-1a501c2b-eaa1-431c-84be-77676ab97763.PNG)

### Food list

* Part of an interaction system with the Bar/Restaurant owner where you can turn fish you catch into food that can potentially lead to clues

![Food list](https://user-images.githubusercontent.com/84751545/164696708-6fb31de7-0ab6-47ee-b89f-a9aa8e4f7d23.PNG)

# Dialogue System
* During a dialogue interaction, the player’s movement controls are deactivated. And the dialogue interaction controls are activated.
### Greeting
NPC’s will introduce themselves to you
A dialogue box will open and the npc’s texts will be displayed
### Small talk
Enact a casual conversation with the NPC, they may offer some information relating to themselves, as well as some history relating to the town.
### Present item
On initiation, the player is prompted with a canvas UI of an inventory menu prompting the player to select an item to present. The player to toggle left and right with the keyboard input A and D, and confirm a selection with the keyboard input E.
The NPC will then present the player with one of three responses: confusion, avoidance, and confession. 
Confusion results in a template response which informs the player that the NPC does not know of the item.
