

# Contents

* [Team](#team)

* [Logo](#logo)

* [Elevator Pitch](#elevator-pitch)

* [Unique Selling Point](#unique-selling-point)

* [The Vision of the Game](#the-vision-of-the-game)

* [Inspiration](#inspiration)

* [Target Audience](#target-audience)

* [Platform](#platform)

* [Game Objective](#game-objective)

* [Gameplay](#gameplay)
	* [Game Controls](#game-controls)
	* [Game Loop](#game-loop)
	* [Game Mechanics](#game-mechanics)
	* [Map](#map)

* [User Interface](#user-interface)

* [Minimum System Requirements](#minimum-system-requirements)
	* [Hardware](#hardware)
	* [Additional requirements](#additional-requirements)

# Team

We are team **Alshobban** consisting of two game developers: **Ayoub Samraoui** -- the team leader and **Hlib Danilov (Gabe)**

# Logo

# Elevator Pitch

Compete with the friends and drive your way through the race. Protect yourself or make others’ lives harder by using power-ups. Think Race Win is a multiplayer quiz racing game where you compete with other players by answering different questions. The quicker you answer — the faster you drive! Increase the difficulty of the questions for your friends or play other dirty tricks — take advantage of any possibility to finish first!

# Unique Selling Point

A racing game that challenges you to learn and use your knowledge

# The Vision of the Game

It’s a gamified open-ended, adaptive racing game where at some certain moments the player needs to answer the questions given correctly but as fast as they can in order to receive some boost and win the race. 

Think Race Win will be played as a multiplayer game to make it more fun and challenging.

The quiz will contain multiple-choice math, history, sports etc. questions where the player needs to answer it. By having a wrong answer the player's speed gets slowed down for a set amount of seconds

# Inspiration

Buzz, Grand Prix Multiplication, Crash Team Racing, Mario Kart, Who Wants to Be a Millionaire

# Target Audience

Everyone 10/16*/18* +
\* — the possibility of inappropriate questions

# Platform

Console, PC, browser

# Game Objective

The game goal is to get the highest score thus winning the race. The educational goal is to gather more knowledge about several subjects, improve your reaction speed and your speed of reaction

# Gameplay

## Game Controls

### Gamepad

#### D-Pad / Left stick

Used to steer during the race phase

#### XYAB

Used to answer the questions during the quiz phase

### Keyboard

#### WASD / Arrow keys

Used to steer during the race phase

#### WASD/ Arrow keys / Mouse

Used to answer the questions during the quiz phase

## Game Loop

![Core Game Loop](https://app.code2flow.com/VOFt93udQHNO.svg)
## Game Mechanics

### Main Menu

- Play
	- [Create room]
	- [Join room]
	- Back
- Settings
	- Controls
	- Music
	- Language
	- Back
- Quit

### Racing phase

#### Controls

- Accelerate (bool)
- Brake (bool)
- Steering (left-right)

#### Mechanics

- **Driving** -- accelerate using the [accelerate] button, when it is not held you [brake]. Press [handbreak] button to engage the handbreak.
	- **Acceleration** -- by pressing the [accelerate] button you accelerate to a certain [speed] and when you release it -- you slowly decrease the speed
	- **Handbreak** -- by pressing the [handbreak] button you decrease your speed extremely fast [and slip].
	- **Steering**
		- **Slow** -- you drive and rotate in the direction you are aiming
		- **Fast** -- you strafe into the direction you are aiming
- **Collision** [with other players] -- when you crash into other vehicle both of you get pushed to the side (imitate a small explosion on the contact point)
- **Collision** [with the environment] -- when you crash into some obstacle you bounce off of it (in the track's direction).
-  **Special environment**
	- Speed-ups
	- Slow-downs
	- Bounce pads
	- Moving obstacles

#### Power-ups

- **Throw a question** -- throws a question to be answered to the closest players in a certain radius. If it is answered correctly the received will continue driving, otherwise will get a slow down for a few seconds
	- **Force-a-question** -- appears when you stash **2 throw a questions**. Using it will cause everyone except of you to receive an immediate question. Those who answer it correctly will continue driving, others will get a slow down for a few seconds
- **Force field** -- everyone who you bump into will bounce off of you while you continue to drive normally (juggernaut)
- **Slippery placeables**

### Quiz phase

Appears in:
- Qualification (kahoot questions)
- After each lap/checkpoint take the controls from the player and force them to the pitstop (answer afap)
- Power-up zone - a part of the track where the large upper part of the screen becomes a question with possible answers visually blending with the track. Choose it by dricing the proper lane, after the end of this zone you will either get the power up or not 

#### Question types

- Choose the correct of four
	- Calculations
	- Pictures
	- Etc.

###  Multiplayer

-   You can create public games, available for everyone
    
-   You can create private games, available to those who were given the password
    
-   You can join one of the rooms already created to start playing the game
    

###   Race settings
    
-   You can customize the topics of the questions
    
-   You can include one or more different topics
    
-   You can add custom questions
    
-   You can choose the preferred game mode
    
-   You can customize the game environment/stage, e.g.: cars, boats, planes, random, etc.
    
-   You can set the maximum number of players
    
-   You can customize the power-ups

## Map

### List of maps

- Racing track
- Mountain road with a lot of hairpin turns
- Cartoony world

### Power-ups

Appear on predefined places and are respawned after a fixed period of time after picked up

# User Interface

Minimalistic and uncluttered, close to Flat UI style

# Minimum System Requirements

## Hardware

* Workstation or laptop form factor
* Acces to the Internet

## Additional requirements

Versions of Chrome, Firefox or Safari that are:  
- WebGL 1.0 or 2.0 capable  
- HTML 5 standards compliant  
- 64-bit  
- WASM capable
