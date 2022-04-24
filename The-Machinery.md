This is a link to a spreadsheet that compiles potential mechanics of the game, while also keeping a score that determines if each mechanic should be added into the game.
https://docs.google.com/spreadsheets/d/1GJj_zJ37iawApHJqmyxFYBTxgxpVsK3BQM9kyfMwzso/edit#gid=0

Please don't edit it unless you are part of our team.

# Fishing system
### Lures
* Description:
  Lures are used for fishing, and can greatly increase the chance of luring specific species of fish.

Information subject to change.

![Fishing Lures](https://user-images.githubusercontent.com/84751545/164681900-32c72938-67a6-4353-8a98-8508e44448dd.PNG)

### Fishing mechanic
* To initiate the fishing state, the player avatar must be facing a water source less than 32 pixels away. When conditions are met, upon pressing the keyboard input E button, the player is prompted to select a lure to fish with. Utilizing the keyboard input A and D to toggle, and hold E to confirm selection.

* Each lure gives a percentage chance of finding specific types of fishes
![image](https://user-images.githubusercontent.com/15475989/164968740-e111c1e5-7528-4762-b489-d5a1f5417fe6.png)
![image](https://user-images.githubusercontent.com/84751545/164683682-13202d52-7871-4a9b-ae40-ea80e6360aaf.png)
![Types of fish (2)](https://user-images.githubusercontent.com/84751545/164683919-c344cc9a-8eb0-439c-aaea-69b0682f0179.PNG)
![Types of fish (3)](https://user-images.githubusercontent.com/84751545/164684102-6426f0f6-7226-4f1c-b1b9-ce0bff212796.PNG)

### Three splash state
* The three splash states indicate the status of the hook in the water. The states include: idle, active, and nibble.
* Idle state indicates that there are no fishes nearby or no fishes are attracted to the lure, this visually represented by a consistent slow and low rippling of waves around the hook.
* Active state indicates that there are fishes nearby and one or more fishes are attracted to the lure. This is visually represented by the bobbing up and down of the hook on the water’s surface, alongside a consistent medium rippling of waves circling the hook.
* Nibble state indicates that a fish has been caught on the hook, and is ready to be caught. This state is visually represented by the fast consistency of large splashes on the water’s surface.

![Splash Mechanic](https://user-images.githubusercontent.com/84751545/164701431-56f91a85-31e0-4a58-9851-66c625145ea7.png)

### Rhythm minigame
* Upon enacting the catching step, the player is challenged to a rhythm minigame in their attempt to catch the fish.
* The rhythm minigame involves the series of timing button presses to the overlapping of music nodes. And each time, a particular music note is played.
* All fishes have a set series of music nodes that construct a melody, but only special fishes that correlate to the story have unique melodies.
![image](https://user-images.githubusercontent.com/15475989/164967980-ab3a8e79-e4e9-4fe4-a6f5-76aba6db35d7.png)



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

## Interrogation mechanic

* After selecting the interrogation option of interaction, the scene will transition to the interrogation depths room (scene). Within the room, the player is presented a mind-map node system of empty glass globe icons as well as a topic written on the right next to the icon each representing a dialogue topic. This could be considered a level selection menu, and the glass globes icons are presented as levels.

* Interrogation depths room is a separate scene from the overworld which will be presented as a dark and gloomy scene to represent the inside of someone’s mind. And the mind-map’s design is loosely based on a detective’s board of evidence linking to each other with red strings.

* Not every dialogue topic is visibly available to the player when the game begins, but may be unlocked over time through progression in the storyline as well as finding specific clues, visiting specific locations, or enacting a particular interaction.

* The player can toggle between each dialogue topic by utilising the keyboard WASD inputs, select a dialogue by pressing the keyboard input E which will open and showcase to the player a series of unlocked and locked subtopics related to the selected main topic. Which will all be linked by a fishing line.

* Players can replay old subtopics to review their evidence.

* Levels are unlocked by obtaining through storyline progression, interacting with specific NPCs, collecting specific evidence, and exploring specific locations.

* Locked subtopics are still shown in the selection menu, but its name is shown as “???” and is unplayable.

* Then the player could select a sub-topic by holding the keyboard input E for a moment to begin the interrogation mini game.

### Interrogation mini game

* The mini game begins in a dark and suffocating underwater screen where a hook sits atop the centre of the scene. And at the bottom of the screen, a dialogue box showcasing the thought response of the NPC you are interrogating.

* The player will have 5 lives, once all 5 lives have been used the interrogation will end and the subtopic, the level will result in a failed screen.

### NPC question selection phase
* 2 question bubbles each showcasing a question of a similar topic will emerge and steadily ascend from the bottom of the screen. The player must select a question bubble to ask the NPC’s thoughts by utilising the keyboard input A and D to move left and right and pop one bubble. Then the NPC’s response phase will begin.

### NPC response phase
* When the player’s hook reaches the red glowing fish swimming located at the bottom of the screen, the hook is then quickly reeled up pulling the fish alongside it. The NPC will present their response(s) to your question. This minigame and response may repeat a few times.

* From completing a subtopic, the player can obtain information in the form of evidence, maps, and texts which may indicate a clue to unlocking the next subtopic level.

# Day and Night system 
* With the day and night system, the player's engagement with the game would differ, during the day, the player would play normally, explore the world hub, interact with NPCs, and move around in a boat in the lake. However during the night, players will be heavily limited in their view of the town, aswell with moving at night, since it would be hard to see further.  Furthermore, some missions would only be available at night, with players also gaining the ability to sneak into areas they are not allowed to access during the day.

### Bar/restaurant
* A location that differs slightly in function in day or night, but serves as a place where additional information can be obtained from the patrons or the bartender. (Subject to change)

### Bartender
* An interactable NPC that can provide the player with crucial guidance in exchange for items.
* Provides the ability to cook unique dishes, each with their own corresponding uses and interactions.

# Map system - (Possibly not needed)
### Mini map
* Mini Map UI that shows the player's current location
* World map can be viewed in full screen mode which may display the locations names, landmarks, and fishes that can be found on certain areas of the lakes.

### Waypoints
* Waypoints allow the player to teleport from one point to another by opening up the map, selecting an unlocked waypoint to, and confirmation teleportation.

* To unlock a waypoint, the player must meet the following requirements: complete a certain part of a story, and by travelling to and interacting with the waypoint.

# Journal system
* The journal’s UI and functions will adopt that of a traditional journal. For instance, book marks will be used as interactive button UIs, and the act of flipping pages as a function, is simulated by the clicking of the right and left borders of the journal.

### Fish encyclopaedia
* Presents to the player sets of information on the fish through visuals and texts. The shown visuals is that of a sprite of the fish, while the information includes: fish name, locations this species of fish can be found, short description of the fish, and an integer variable of the number of this fish the player owns. This can be viewed on the right page of the journal after clicking on a fish.

* Fishes are displayed in an inventory layout where each fish as an item is displayed as an interactable button presented as a box that contains the icon and name of the fish. This inventory is displayed on the left page of the journal.

* The encyclopaedia will only showcase previously caught fishes with its correct sprite and name. While unknown and uncaught fishes are depicted with a dark-grey sprite with a question mark drawn at the centre, and the fish named in string “???”.

* The player’s current fish caught will be displayed at the very top of the journal.
Two integer variables fishCaught and fishTotal will be displayed as “fishCaught / fishTotal” with a string “of Fishes caught” to the right.

### Evidence notes
* Takes notes of evidence that could lead to solving a mystery

### Miscellaneous inventory
* Stores items such as cooked food, maps, and other event or story items.

### Missions menu
* Story missions and other missions are listed within the missions menu that can be accessed through the journal.
* Missions menu keep track of all currently in progress missions in which the player can revisit.