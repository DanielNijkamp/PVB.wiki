


## Summary

### Purpose of Document

The purpose of this document is to provide a comprehensive outline of the functional design considerations for the game development project. It aims to establish a clear understanding of the game's requirements, features, and overall functionality to guide the development process effectively.

### Scope

This document convers the functional aspect of the game, including game design, mechanics, features and more which can all be found below. 

### Target Audience

We decided to not target a super specific demographic/group since we believe the game we are making is able to be played by people from young to old. from gamers to people who dont game alot. 

## Project Overview

This sections includes information about the project itself, information about the client, nessicary requirements and what we want to achieve with our game via objectives.

### Background

The project came from the game studio [`Paladin Game Studios`](https://paladinstudios.com/). One of the 3 clients for the exam, they are known for their games with simple artstyle and unique gameplay. They strive to create games that are available for a wide audiance, have positive impacts on people and are not afraid to against the norm.


### Requirements

Paladins is searching for new innovative game ideas that emphesises a positive message. For this reason they want to create a **`Uplifting, Co-operative, local multiplayer`** game. the idea is to have people play at the tip of their seat and that the **`gameplay invites the players to cooperate with each other to reach a common goal`**. The game needs to hold up the uplifting values of Paladins and thus should have a positive setting simular to "Overcooked" or "Moving Out" rather than something violent like "Diablo" or "Call of Duty"

The requirements previously mentioned aswell as other additional requirements are listed as followed:

<ul>
<li><strong>Positive setting for game concept</strong></li>
<li><strong>Cooperative local multiplayer</strong>: Coop local multiplayer where working together is the key to success</li>
<li><strong>Game should be able to be run on PC</strong></li>
<li><strong>Players should be able to use controllers/gamepads</strong></li>
<li><strong>Minimum of 2 players</strong>: The amount of players can be as high as we want but should atleast have 2 players as a minimum</li>
<li><strong>Competition is non-exclusive</strong>: using a mimimum of 2 players the gameplay could also include some competition between players. for example having a 2V2 format</li>
<li><strong>Atleast 1 new element that makes the game unique in current day market</strong></li>
</ul>

Some bonus points are:

<ul>
<li><strong>Physics-based gameplay</strong>: This is because it fits nicely in Paladin's portfolio</li>
<li><strong>Game should be accesable to a large audiance</strong></li>
</ul>

### Objectives

As stated before Paladin studios has obvious objectives it wants with its games. we want to achieve the same goals they strife to achieve with their games.

We want our game to be a light-hearted experience that is not only for a small group of people but a large audience. it should be a game that is easy to pick up and fun to play with other people and should encourage cooperative play.

## Functional requirements

### Game Idea

Our game idea is to have a jungle-themed dungeon crawler game that uses lights as the puzzle mechanic where 2 players need to solve puzzles using lights in various ways to get treasure at the end. the players need to work together as rooms are split up into 2 sections where the players are seperated and need to communicate to solve the puzzle.

### Unique selling point

The unique selling point is that we have unique puzzles ideas where the players need to use lights to solve the puzzle. they also are in 2 different sections split up so they need to communicate and help each other across the glass that is in the middle of the room dividing them.

### Scope

We decided to start with a small game scope initially and allow it to be extended in the future if need be. This is to make sure we have enough time to create a smaller yet polished game where we can reserve time for polishing

### Gameplay flow

The gameplay flow will be as follows:

<ul>
<li>Players will que up and start the game</li>
<li>Players spawn in a starting area and can proceed into the dungeon</li>
<li>Players now need to solve  a puzzle</li>
<li>Once completed they can enter a hallway. the game will only progress once all players step into the hallway</li>
<li>This loop continues until the players reach the vault where they will be awarded treasure</li>
</ul>

### Game Mechanics

#### Puzzles

We have several puzzles where light is used to solve it. most of them are also a shared puzzle where the players are split up into 2 sections with a glass wall in between them.

<details>
<summary>Puzzle 1: Lights/Shadow</summary>

This puzzle is about having a light on one side of the room and a wall with a outline on the other side. the idea is to move pillars where with the pillars you can create a shadow. each pillar has just a piece of the image thats needed to complete so you have to figure out how to oriente the pillars in such a way that it makes a complete image. both players have different pillars they need to move on their side of the room so they need to work together to make a complete image:

<img src="https://github.com/DanielNijkamp/PVB/assets/70896820/2cd46ff2-7c37-4d64-b8ed-ca7b92e21ef9" width="500" heigh="500"></img>
</details>







