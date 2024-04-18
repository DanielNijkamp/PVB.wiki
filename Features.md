# Features

This document is to show off each feature that has been made in the team. this first section provided a structured way to navigate this page.

There is documentation per section of the team: Art and Dev. foreach individual feature is also displayed who created it. 


| [`Developers`](#developers)   | Creator   |
|-------------|-------------|
| [`Player Movement`](#player-movement) | Daniel Nijkamp |
| [`Player Interaction`](#player-interaction)  | Daniel Nijkamp|
| [`Camera System`](#camera-system) | Joao Jubitana|

| [`Artists`](#artists)   | Creator   |
|-------------|-------------|


## Developers

### Player Movement by Daniel Nijkamp

### Info:

#### Linked userstory: [`US 4`](https://trello.com/c/mk7WAEOj/13-us-04-as-player-i-want-to-have-a-player-so-that-i-can-interact-with-the-game)

#### Linked Scripts: 

- [`Direction`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/Direction.cs)
- [`DirectionMediator`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/DirectionMediator.cs)
- [`DirectionSetting`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/DirectionSetting.cs) 
- [`DirectionSettings`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/DirectionSettings.cs)
- [`Movement`](https://github.com/DanielNijkamp/PVB/blob/master/Assets/Scripts/Player/Movement.cs)

### Contents

<ul>
<li><a href="#event-based-input">Event-based input</a></li>
<li><a href="#world-independant-vector3">World-independant Vector3</a></li>
<li><a href="#charachter-controller-movement">Charachter controller movement</a></li>
<li><a href="#movement-uml">Movement UML</a></li>
</ul>

#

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
|![MovementUML](https://github.com/DanielNijkamp/PVB/assets/70896820/553dd059-b6d3-45fc-a0d3-9458842cbe73) |
|:--:| 



___
<p align="center">End of Section</p>

___


### Player Interaction by Daniel Nijkamp

### Info:

#### Linked userstory: [`US 4`](https://trello.com/c/mk7WAEOj/13-us-04-as-player-i-want-to-have-a-player-so-that-i-can-interact-with-the-game)

#### Linked Scripts: 

- [`Interactable`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Player/Interaction/Interactable.cs) 
- [`Grabable`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Player/Interaction/Grabable.cs)
- [`Grab`](https://github.com/DanielNijkamp/PVB/blob/develop/Assets/Scripts/Player/Interaction/Grab.cs)

### Contents

<ul>
<li><a href="#interaction">Interaction</a></li>
<li><a href="#grabbing">Grabbing</a></li>
<li><a href="#grabable">Grabable</a></li>
<li><a href="#interactivity-uml">Interactivity UML</a></li>
</ul>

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



