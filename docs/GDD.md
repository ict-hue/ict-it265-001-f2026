# Game Design Document

>**Game Design Document Outline**

*A game design document is a blueprint from which a game is to be built.  As such, every single detail necessary to build the game should be addressed.  The larger the team and the longer the design and development cycle, the more critical is the need.  For your purpose, the intent is to capture as much as possible of your design.  I want you to think big…bigger than what you are able to develop.  I also want you to be clear about what the software delivers and what the design entails.  My recommendation is that you define the ultimate game and then clarify what it is that you have developed.  If you are finding it too difficult to do that, you may produce too documents.*

## Overview

### Game Concept

Bioslam is a game with the gimmick where a death is not the end of a card. The revive mechanic creates a complexity around sacrificing cards, and can create ideas of momentum due to the max energy cost of the method.

### Genre

Card Game

### Target Audience

TCG players, strategy players

### Game Flow Summary

The player moves through a simulated battlemat, and plays cards from a simulated hand. They take actions of deployed cards by clicking on them during different phases of combat.

### Look and Feel

The game is very simplistic; and instead focusses on the mechanics.

## Gameplay and Mechanics

### Gameplay

#### Game progression

Max Energy to play cards with escalates with turns, but can be cut down if one makes an Amalgam. 

#### Objectives

The goal is to take down the opposing player by getting their health to zero.

#### Play Flow

The game composes of turns alternating between the two players, making it feel like a back-to-back battle.

### Mechanics

What are the rules to the game, both implicit and explicit.  This is the model of the universe that the game works under.  Think of it as a simulation of a world, how do all the pieces interact?  This actually can be a very large section.

- Cards can be played onto the battlefield based on their cost.
- Cards can attack on their turn during the Attack Phase, but become tapped after and are unable to act until the user's next turn.
  - They cannot choose who they are attacking
- During the defend phase, the opposing player can choose who to block with what;
  - Defending cards deal damage back
  - There is no over-damage
- During the end phase:
  - Everyone attacks their targets
  - If an attacker has no target, it attacks the enemy player.
    - The amalgam body blocks for the enemy player.
- Before the attacking phase (main phase) Amalgams be formed from 3 dead creatures, taking the attack from one, health of another, sigils of a third.
  - The cost of the card is equal to the combined cost of all 3 cards, and takes away from max energy (regular energy is uneffected).

#### Actions

Simple ui indicators are used as buttons.

#### Combat

The only combat is through gameplay; there is no real story.

#### Economy

The economy of the game is energy; You gain 2 max energy per turn, energy replenishes every turn, and energy is used to play cards. When creating an amalgam, Max energy is drained, and half is refunded on the Amalgam's death.

#### Screen Flow

A graphical description of how each screen is related to every other and a description of the purpose of each screen.

### Game Options

What are the options and how do they affect gameplay and mechanics?

Players not only get to chose the cards they play, but can also chose which aspects of a dead card to put into an amalgam.

## The Story, Setting, and Character

There is no story, but the game takes places place in a lab and the Characters are experiments in the facility.

## Levels

The game does not have levels.

## Interface

### Visual System

The game has a HUD for the Players energy and health, and UI for the graveyard mechanics and general card use.

### Control System

The player can play cards directly from their hand to the battlefield, and they can either select cards to attack or choose cards to directly block others.

## Technical

### Development Hardware and Software (including game engine)

Godot, Aseprite, Krita

### Network requirements

N/a
