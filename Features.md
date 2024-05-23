# Features

This document is to show off each feature that has been made in the team. this first section provided a structured way to navigate this page.

Each feature includes the name of the developer(s) that worked on it, linked userstories, links to scripts in github and explanation about the feature itself including a UML. 


| Feature   | Creator   |
|-------------|-------------|
| [`Player`](#player-by-daniel-nijkamp) | Daniel Nijkamp |
| [`Testing tools`](#testing-tools-by-daniel-nijkamp)  | Daniel Nijkamp|
| [`Gameflow`](#gameflow-by-daniel-nijkamp-and-joao-jubitana)  | Daniel Nijkamp & Joao Jubitana |
| [`Camera System`](#camera-system-by-joao-jubitana) | Joao Jubitana|
| [`Sequence System`](#Sequence-system-by-Joao-Jubitana-and-Jordan-Ross) | Joao Jubitana & Jordan Ross |
| [`Light Shadow Puzzle System`](#Light-Shadow-puzzle-by-jordan-ross) | Jordan Ross|
| [`Light Matching Sequence System`](#Light-Matching-Sequence-System-by-Jordan-Ross) | Jordan Ross|
| [`Lose Condition`](#Lose-Condition-by-Jordan-Ross) | Jordan Ross|

___
<p align="center">End of Section</p>

___


### Player by Daniel Nijkamp

### Info: 

This feature has multiple sections each with their own explanation

#### Linked userstory: [`US 4`](https://trello.com/c/mk7WAEOj/13-us-04-as-player-i-want-to-have-a-player-so-that-i-can-interact-with-the-game)

#### Linked Scripts: 

- Movement: 
  - [`Direction`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/Movement/Direction.cs)
  - [`DirectionMediator`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/Movement/DirectionMediator.cs)
  - [`DirectionSetting`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/Movement/DirectionSetting.cs) 
  - [`DirectionSettings`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/Movement/DirectionSettings.cs)
  - [`Movement`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/Movement/Movement.cs)
  
- Interaction:
  - [`Interactor`](#) 
  - [`Interactable`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Player/Interaction/Interactable.cs) 
  - [`Grabable`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Player/Interaction/Grabable.cs)
  - [`Grab`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Player/Interaction/Grab.cs)

- Player Manager:
  - [`Player Manager`](#)

### Contents

- [`Movement`](#movement):
  - [Event-based input](#event-based-input)
  - [World-independant Vector3](#world-independant-vector3)
  - [Charachter controller movement](#charachter-controller-movement)
  - [Movement UML](#movement-uml)
- [`Interaction`](#interaction):
  - [Interaction](#interaction)
  - [Grabbing](#grabbing)
  - [Grabable](#grabable)
  - [Interactivity UML](#interactivity-uml)
- [`Player Manager`](#playermanager):
   - [Input handling](#input-handling)
   - [Player Spawning](#player-spawning)
- [`Animation`](#animation):
  - [Animations](#animations)
  - [Layer blending](#layer-blending)
  - [Avatar masks](#avatar-masks)


### Movement

#### Event-based Input

For our project we wanted to have our input be event based and for that we need to use [`Unity's New Input System`](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/index.html). This is more performant out-of-the-box since we are not polling input. it also nicely fits our event-driven design for our classes and systems. 

The values recieved from the input system are a `Vector2` and we have a Movement script that takes in this vector2 and moves our player

| ![MappedEvents](https://github.com/DanielNijkamp/PVB/assets/70896820/09ce0643-672d-40e6-8bf6-4ec582675f18) | 
|:--:| 
| *Player movement methods mapped to input events passing `CallbackContext` from which values are read from* |



| ![Inputs](https://github.com/DanielNijkamp/PVB/assets/70896820/f099e949-bbf3-48e6-8e51-3ae7411b7de8) |
|:--:| 
| *Input map containing all input mappings of controller and keyboard* |

#### World-independant Vector3

Our player movement is WASD and the camera perspective is top down. we want the movement to be done equal to the camera's movement however we could have that the camera rotates or moves in different ways. using Vector3 is possible but only without rotation. Then i decided to create a mediator that takes the input from the input system and transforms it so we can move independantly from the world and camera along world vectors.

We have a scriptable object named [`DirectionSettings`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/DirectionSettings.cs) where a array of [`DirectionSetting`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/DirectionSetting.cs)'s are stored. a directionSetting is a way of mapping a certain direction to a `Vector3` value. so Up can be `Vector3.Up` or `Vector3.right`. We can set a value foreach direction and save this as a setting. we can then also then switch settings if we ever needed to rotate the camera without it influencing the movement. 


| ![DirectionSettings](https://github.com/DanielNijkamp/PVB/assets/70896820/dfa93f56-41e3-44d3-b3db-ddc095a96202)|
|:--:| 
| *Scriptable object where you can switch between different settings to use* |


#### Charachter controller movement

In our movement script we update the input we recieve via events. but move our player via `FixedUpdate` like one normally would. Any inputs we recieve are stored and used in the next frame where the input is passed to the [`DirectionMediator`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/DirectionMediator.cs) which returns a vector2 that the player can use to move the model

| ![Movement](https://github.com/DanielNijkamp/PVB/assets/70896820/89a983bb-ebe5-4238-8b57-87e8de8bbd5f) |
|:--:| 
| *Raw input from Unity is transformed via the mediator and then used inside the movement script* |


##### Movement-UML
|![Movement UML](https://github.com/DanielNijkamp/PVB/assets/70896820/bdc9585a-830a-4bb8-92e5-b71de89822e6) |
|:--:| 


#### Interaction

For interaction we have a way of checking if the player is near the interactable that the player is able to interact with that interactable. we have `onTriggerEnter` and `onTriggerExit` events that will be used in combination with a UI script to show the player that he can interact with the object.

The onEnter and onExit events also enable and disable a `InputAction` which enable or disable the input for that interactable. making it so that you are able to interact with that interactable

|![Interactable](https://github.com/DanielNijkamp/PVB/assets/70896820/acfef9a0-3a3d-4cf8-9d9b-60497b6219ea) |
|:--:| 
| *Interactable script seen via the inspector with debug methods that are called* |

#### Grabbing

We have a seperate script on the player that checks if any Grabables are nearby and are not owned by a player. it will then grab the nearest. It also has the same functionality as the interactable where it checks if objects are near and then enables the input for that object. in this case it check if any grabable are in range and enables the input to enable grabbing. 

|![Grab](https://github.com/DanielNijkamp/PVB/assets/70896820/de0a71f3-3c88-49ed-ae08-da6aa084f23f) |
|:--:| 
| *Grab script as seen via the inspector with some events and settings* |


#### Grabable

This script is used by the grab script to notify if a object is owned and also enabled/disables physics on the object if it  has been picked up. if it has been picked up it will update its position to the player's grabPosition while being owned by someone. it also has events for if we want to activate sounds or something else

|![Grabable](https://github.com/DanielNijkamp/PVB/assets/70896820/6e34db0e-ade4-4cc3-89bb-6e3392b616bd) |
|:--:| 
| *Grabbable as seen via the inspector* |

#### Interactivity UML

|![Interactivity UML](https://github.com/DanielNijkamp/PVB/assets/70896820/51976d23-a7a2-47e0-9157-98bfff8cdf81) |
|:--:| 

___
<p align="center">End of Section</p>

___

### Testing tools by Daniel Nijkamp

### Info

### Contents

- Debugger
- Input Debugger
- Transition
- Tooling UML

#### Debugger

Since most of our game uses UnityEvents we sometimes want to debug if a event is fired. for this i created a super simple script so we avoid having `Debug.logs` or `prints` in our code. if we have a event we can drag our debugger into it and call the Log method with a string as parameter. we can do all of this in the inspector instead of via our code. 

| ![Debugger](https://github.com/DanielNijkamp/PVB/assets/70896820/622d4cd0-1c94-44f4-b166-c3c96a706a7b) | 
|:--:| 
| *Simple implementation of the debugger.* |

| ![DebuggerExample](https://github.com/DanielNijkamp/PVB/assets/70896820/73229dc9-3467-419c-ab79-f4c6c9dd8dbe) | 
|:--:| 
| *Example of the debugger being used to log when the player joins and leaves.* |


#### Input Debugger

We might want to debug some methods when we press a button, for this we have the input debugger. in the inspector we can create a new input action where we can assign any button from Unity's input system. then we have also have a event where we can drag into a method to call once that input action is called. 

| ![InputDebugger](https://github.com/DanielNijkamp/PVB/assets/70896820/98cd03a0-59cd-429a-817a-3a87ded22293) | 
|:--:| 
| *View in inspector showing that we can create key-event bindings and assign methods in those events.* |

#### Transition

An issue we had is we wanted to call methods in a delayed order. but to have this for multiple objects and with hard-coded IEnumerators seemed inpractical. so i created a transition script where you can create multiple steps that hold UnityEvents that can all be called in order with a delay between each of them. in the inspector you can assign to each event what methods to call and the interval value (how long to wait in between steps)

| ![Transition](https://github.com/DanielNijkamp/PVB/assets/70896820/dc9cd320-3c13-4482-81f5-b1e7c125bca4) | 
|:--:| 
| *Transition has interval and steps which are events that have methods to call.* |

#### Tooling UML

| ![TestingTools](https://github.com/DanielNijkamp/PVB/assets/70896820/281dff90-e0db-458e-ab29-61e04f6e6b05)| 
|:--:| 
| |




___
<p align="center">End of Section</p>

___


### Gameflow by Daniel Nijkamp and Joao Jubitana

### Info:

#### Linked userstory: [`US 17`](https://trello.com/c/8Yppsxvp/63-us-17-as-a-developer-i-want-to-have-a-working-gameplay-flow-so-the-player-can-play-from-start-to-finish)

#### Contents:

- Corridor
- Player Teleporter
- Corridor & Player Teleporter UML

#### Linked Scripts: 

- [`Corridor`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Gameflow/Corridor.cs)
- [`Player Teleporter`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Gameflow/PlayerTeleporter.cs)

#### Corridor

We have the corridor prefab that will act as the transition object from puzzle to puzzle. the corridor script inherits from EventTrigger and checks how many players are nearby and if all players are nearby it will transition them to the next puzzle. 

| ![corridor](https://github.com/DanielNijkamp/PVB/assets/70896820/a1860d4c-50c1-4955-abd7-43a04b8df8c1) | 
|:--:| 
| *Corridor script viewed from the inspector.* |

The corridor script also uses the Transition script to make the processes of moving between level smoother by doing this in steps instead of everything instantly. 

#### Player teleporter

Once the corridor has signaled to move to the next puzzle it will call the teleport method on the PlayerTeleporter to move the players to the next position, previously we would instantly teleport the player instantly but that was too sudden on the eyes. so now we have that they move smoothly to the next position.

| ![PlayerTeleporter](https://github.com/DanielNijkamp/PVB/assets/70896820/89782d50-b2b2-462a-bfbd-aebee7abb851) | 
|:--:| 
| *Internal logic showing that the players are smoothly moved to the next position* |

#### Corridor & Player Teleporter UML


| ![Blank diagram (1)](https://github.com/DanielNijkamp/PVB/assets/70896820/44fc7b68-c5da-46ff-bd74-e627c0eeb26c) | 
|:--:| 
| |


___
<p align="center">End of Section</p>

___

### Camera system by Joao Jubitana

### Info:

#### Linked userstory: [`US 08`](https://trello.com/c/HlPC93qq/17-us-08-as-player-i-want-to-have-a-smart-camera-system-where-multiple-players-can-be-in-view-at-once-so-everyone-i-play-with-can-s)

### Contents

- [Cinemachine](#Cinemachine)
#


#### Cinemachine
<a name = "Cinemachine"></a>
[Cinemachine](https://unity.com/unity/features/editor/art-and-design/cinemachine) is a unity package that developers can import for a camera management system. Cinemachine has multiple options and configurations to manage your cameras in your scene without using code.<br>
We specifically used the the [group target](https://docs.unity3d.com/Packages/com.unity.cinemachine@2.3/manual/CinemachineTargetGroup.html) function to ensure that the camera not only tracks the players but also keeps them and the level on screen.

#

### Sequence system by Joao Jubitana and Jordan Ross

### Info:

#### Linked userstory: [`US 15`](https://trello.com/c/YYSzSAne/39-us-15-as-developer-i-want-to-have-individual-components-i-can-use-to-compose-puzzles)
#### Linked userstory: [`US 19`](https://trello.com/c/hQwjwP3Y/72-us-19-as-a-player-i-want-to-have-a-light-switching-puzzle-so-that-we-have-something-more-simpler-but-still-fun-to-play)

#### Linked Scripts: 
Base scripts <br>
- [`Sequence manager`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Puzzles/LightSequencePuzzle/LightSequenceManager.cs)
<br>Implementations 
- [`Symbol tile`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Framework/Puzzles/SymbolPuzzle/SymbolTile.cs)

### Contents

- [Sequence System](#SequenceSystem)
- [Symbol item](#SymbolItem)

<a name = "SequenceSystem"></a>
#### Sequence System 

The Symbol plementations 
[`"Symbol sequence manager"`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Framework/Puzzles/SymbolPuzzle/SymbolSequenceManager.cs)
component is a example of the implementation of the 
[`"Sequence manager"`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Framework/Puzzles/DynamicBaseClasses/SequenceManager.cs)
script. In this case it is used to create  a sequence of symbols for the player to repeat in order to complete the puzzle in question.
<br>

![sequence system component](https://cdn.discordapp.com/attachments/1229166957085851658/1230160126158176256/image.png?ex=66324ee5&is=661fd9e5&hm=6529bda6f1ddbc02c15d602a0fdd1fb71e37938a32c5954ada68200ff2740050&)

| Attribute |Function |
|:--:|:--:|
| On Solved() | This event will be called after the puzzle is completed this even will fire off to ensure that the game can continue   |
| On Reset() | This event will be called after the the player did the puzzle wrong and should be used for elements outside of the sequence to reset  |

#### Uml
![Sequence manager](https://github.com/DanielNijkamp/PVB/assets/70643013/6447af8b-1262-48e9-a909-9edca15eb076)


The sequence manager is a interface that can be used to implement a sequence into a puzzle.<br>
One example of this is the Symbol sequence manager. <br>
#

<a name = "SymbolItem"></a>
#### Sequence item

The [`"Sequence item"`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Framework/Puzzles/DynamicBaseClasses/SequenceItem.cs) is a abstract class that can be inherited to handle the input of the player for the sequence system. <br>
It will recieve a type and will then submit the given as a value to the manager script in out current cast it should give a symbol or None as a default value. In the image you can see a example of the[`"Symbol tile"`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Framework/Puzzles/SymbolPuzzle/SymbolTile.cs) class
<br>

![Sequence Item Image](https://cdn.discordapp.com/attachments/1229166957085851658/1230160278214410311/image.png?ex=66324f09&is=661fda09&hm=3eab60e3f4e42e711b5866939cc2479139b2eed12b2487ad1f5b90bbbb547e14&)

| Attribute |Function |
|:--:|:--:|
| On Activate() | This will be called when the object is activated which should submit the value to the sequence and handle the activation of the object   |
| Item Value | This is a dynamic type which can be set in the script when inheriting the script. This is the value that will be submitted on activation to the Sequence manager  |

#### Uml
![Sequence Item](https://github.com/DanielNijkamp/PVB/assets/70643013/f171a813-2dd3-4624-834e-3b4e327bb349)

The Sequence Item class is a abstract class that can be inherited by other classes in to become a part of the sequence puzzle and be able to submit a player input to the puzzle.

### Light Shadow puzzle by Jordan Ross

### Info:

#### Linked userstory: [`US 18`](https://trello.com/c/ohQiRLe9/71-us-18-as-a-developer-i-want-to-have-the-ability-to-move-statues-around-to-complete-a-puzzle)

#### Linked Scripts: 

- [`PillarManager`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Puzzles/Pillars/PillarManager.cs)
- [`Pillar`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Puzzles/Pillars/Pillar.cs)

### Contents

<ul>
<li><a href="#light-shadow-pillar-puzzle">Light-shadow-pillar-puzzle</a></li>
<li><a href="#PillarManager-inspector-explanation">PillarManager inspector explanation</a></li>
<li><a href="#PillarManager-UML">PillarManager UML</a></li>
</ul>

### light shadow pillar puzzle

For our puzzle we wanted to use pillar objects to be able to be picked up and moved around, in order to put the puzzle pieces called pillars into the right places. When all the pillar pieces are put into the right places they will be locked there to show the player that they found the right place. When the pillar gets locked in place it also rotates to the right direction to match the shape of the cirkel. If all four of the puzzle pieces are put in the right place they make a cirkel togheter. Once the cirkel is completely filled with shadows then the puzzle is completed and the players can move on to the next level. 

The Pillar script is used to communicate with the puzzle pieces and to lock positions of the pieces once they got into an Ontrigger event. Now that the puzzle piece (pillar) is put into the right position the script makes sure to rotate the pillar into the right direction to prevent the cirkel not being filled completely. The pillars can be moved around with the help of the grabable script. during the moving around the pillars will rotate with the direction of the players this is why the pillar script puts the rotation back in the right way once the puzzle piece is put into the right place.


![pillar script](https://github.com/DanielNijkamp/PVB/assets/70896941/f8e1318d-2a47-44ee-bc0e-aa436df52931)
|:--:| 
| *PillarManager script* |

![pillar manager script](https://github.com/DanielNijkamp/PVB/assets/70896941/fa770c14-91b7-4945-a460-723d85586189)
|:--:| 
| *Pillar Manager script shows when the event is called* |

#### PillarManager inspector explanation

Using all four puzzle pieces in the list, when all these pieces are assigned then the script checks if the pieces are alligned on there correct positons this is checked togheter with the Pillar script from earlier. Once all the pieces are in place the OnCompletion event gets triggered followed by the door annimation to allow the player to switch to the next level in the game.


![pillar manager](https://github.com/DanielNijkamp/PVB/assets/70896941/db7f8fea-489b-4934-b564-b1a877033097)
|:--:| 
| *Assigned list of all the pillars ( puzzle pievces ) followed by the completion events* |

### PillarManager UML

![Blank diagram (1)](https://github.com/DanielNijkamp/PVB/assets/70896941/fd06f5f1-925d-4295-8b7e-349ad0586229)
|:--:| 


___
<p align="center">End of Section</p>

___

### Light Matching Sequence System by Jordan Ross

### Info:

#### [Linked userstory: [`US 19`](https://trello.com/c/hQwjwP3Y/72-us-19-as-a-player-i-want-to-have-a-light-switching-puzzle-so-that-we-have-something-more-simpler-but-still-fun-to-play)


#### Linked Scripts: 

- [`LightSequenceManager`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Puzzles/LightSequencePuzzle/LightSequenceManager.cs)
- [`Toggleable`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Puzzles/LightSequencePuzzle/Toggleable.cs)
- [`ObjectToggler`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Puzzles/LightSequencePuzzle/ObjectToggler.cs)

### Contents

<ul>
<li><a href="#light-sequence-button-puzzle">Light-sequence-button-puzzle</a></li>
<li><a href="#Activating-buttons-explanation">Activating-buttons-explanation</a></li>
<li><a href="#Light-Sequence-Manager-Inspector</a></li>
</ul>


### Light Matching Sequence by Jordan Ross

The light sequence button puzzle uses 8 different buttons across a split room. The 2 players have to work together to find the right combination of buttons and activate the buttons in the right sequence this way all the buttons light up and the puzzle is then finished. The difficult part off this puzzle is that every button disables another button or more buttons, so you actually need to work together to find the right combination to solve this puzzle.


### Activating buttons explanation

To activate all the buttons in the split room we made an toggable script this way we can toggle the toggleble class instances, this way we have a network of toggleble buttons and when the right sequence is toggled it will call the ontoggle event on all the toggleble objects listed in it's targets array. Then the ontoggle event is called and the door is opened to the next area. To showcase when an button is toggled or not we simpily used a material that we turn on or off when the button is toggled on or off. The material is glowing which helps to illustrate more clearly if you activated the button, when all the buttons light up then the puzzle is complete. This part is done in the Toggleable script that works together with the ObjectToggler script.

### Light Sequence Manager Inspector

uhefuehfehfuehfu


![image](https://github.com/DanielNijkamp/PVB/assets/70896941/dd90c113-b045-4df7-a1ef-d9e5f5b0ea9c)
|:--:| 
| *Light sequence manager script shows how the objects are being toggled* |


The light sequence manager is used to complete events using the event manager from the script and connecting the proper events in the unity inspector. These events make sure that the lights buttons work properly and can be turned on and off. When the light sequence puzzle is finished the animations will be played of the doors and once the players move through the doors the main camera's change their positions to the next puzzle game. This is all done in the inspector using Unity events.

![light sequence manager script](https://github.com/DanielNijkamp/PVB/assets/70896941/25077f1c-630b-43cb-8475-4adad18d4db4)
|:--:| 
| *Light sequence manager script shows how the objects are being toggled* |


![Object toggler](https://github.com/DanielNijkamp/PVB/assets/70896941/55fe6152-7e60-4664-8980-ae1864fe6529)
|:--:| 
| *Object toggler script changes the IsActive states and changes the two materials to showcase the button is turned on* |


![light sequence manager inspector](https://github.com/DanielNijkamp/PVB/assets/70896941/1f6ef87e-164d-4dae-b578-83b68ba560bd)
|:--:| 
| *Object toggler script changes the IsActive states and changes the two materials to showcase the button is turned on* |

### UML

![UML Sequence Manager](https://github.com/DanielNijkamp/PVB/assets/70896941/6bbbdb51-03c2-4cd9-a587-5073f088381a)

___
<p align="center">End of Section</p>

___

### Lose Condition by Jordan Ross

### Info:

#### Linked userstory: [`US 25`](https://trello.com/c/pdLPQIkh/107-us-25-as-a-developer-i-want-to-have-a-lose-condition-in-the-game-so-that-the-game-has-some-competition)

#### Linked Scripts: 

- [`Timer`](https://github.com/DanielNijkamp/PVB/blob/feature/LoseCondition/Assets/Scripts/UI/UI%20Script/Timer.cs)

### Contents

<ul>
<li><a href="#Lose-Condition-Timer">Lose-Condition-Timer</a></li>
</ul>


### Lose Condition Timer

I made a simple countdown timer as a lose condition for our game, I thought this was fitting for our puzzle based game because this way the players actually have a purpose to finish the puzzle in time instead of feeling repeditive because there is no rush. When the timer passes five minutes the numbers turn red and the players gets transported to the main menu and can try again. If the player finishes the puzzle in time and passes through the door the next puzzle will start and the timer will be reset giving the players 5 min time for the next puzzle too.

![timer script](https://github.com/DanielNijkamp/PVB/assets/70896941/34cbefee-caca-4c3b-8529-d1a2f4aa7a65)
|:--:| 
| *Countdown timer script with reset function to work properly with the two puzzles in game* |

### UML

![UML Timer](https://github.com/DanielNijkamp/PVB/assets/70896941/42f05a47-a103-4583-8135-8171fa31ba0d)

___
<p align="center">End of Section</p>

___

