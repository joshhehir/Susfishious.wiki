# Fishing system
### Lures
* Description:
  Lures are used for fishing, and can greatly increase the chance of luring specific species of fishes.

Information subject to change.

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
* A dialogue box will open and the npc’s texts will be displayed
### Small talk
* Enact a casual conversation with the NPC, they may offer some information relating to themselves, as well as some history relating to the town.
### Present item
* On initiation, the player is prompted with a canvas UI of an inventory menu prompting the player to select an item to present. The player to toggle left and right with the keyboard input A and D, and confirm a selection with the keyboard input E.

* The NPC will then present the player with one of three responses: confusion, avoidance, and confession. 

* Confusion results in a template response which informs the player that the NPC does not know of the item.

* Avoidances result in a template response and reaction which informs the player that the NPC knows of the item, but is unwilling to disclose the information.
* Confession results in a unique response and reaction whereby the hidden information involving that item is disclosed to the player. This could result in the player obtaining an item(s) to further their story progression.

* Responses and reactions regard both written and visual aspects. For instance, were the NPC to provide an avoidance response, narratively this is to be indicated. And visually, they are to express this feeling.

### Dialogue box
* When the player is nearby and facing an NPC within a 32 pixel radius, an intractable UI “(E) Talk” will popup besides the NPC allowing the player to choose 4 options of interaction. These 4 Interactions are: greeting, small talk, present item, and interrogation. Only key NPCs will have the interrogation option and present item.

* And these interactions will be presented through UI buttons, controlled by the keyboard inputs: W for up, S for down, and E to confirm selection.

### Interrogation mechanic

* After selecting the interrogation option of interaction, the scene will transition to the interrogation depths room (scene). Within the room, the player is presented a mind-map node system of empty glass globe icons as well as a topic written on the right next to the icon each representing a dialogue topic. This could be considered a level selection menu, and the glass globes icons are presented as levels.

* Interrogation depths room is a separate scene from the overworld which will be presented as a dark and gloomy scene to represent the inside of someone’s mind. And the mind-map’s design is loosely based on a detective’s board of evidence linking to each other with red strings.

* Not every dialogue topic is visibly available to the player when the game begins, but may be unlocked over time through progression in the storyline as well as finding specific clues, visiting specific locations, or enacting a particular interaction.







