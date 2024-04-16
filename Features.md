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
</ul>

#### Interaction

#### Grabbing

#### Grabable





