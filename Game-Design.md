_I Remember_ is a 3D side-scrolling platformer that utilises a 2D background.

Audience: Late high school to early adult (15-25), with a focus on girls, and casual gamers.

Engine: Unity

***

# Design Pillars

## 1. Psychological (_this may need to be updated?_)

??? I Remember is psychological as the whole game revolves around a girl retaining her memories. As she progresses throughout the game, we see her emotional and mental state through atmosphere and art, as well as what parts of the story are revealed. For example, use of gloomy colours reflect her feelings during a particular moment in her life that the player is playing through. Eg, Players going through the attic in Level 1 may notice dark colours that reflect how scared the girl felt at that time in her childhood.

(Maybe this could be changed to "Art and Emotion", since a lot of this is explaining how the art style of the game will reflect certain parts of the girl's life.)

## 2. 3D Side-scroller

The player should encounter obstacles (monsters/puzzles) that will challenge them through the level. The player can only move left, right, up (jump) and down.  

## 3. Atmospheric and Story Driven

Everything should tie back to the story of the girl finding her memories. As she progresses through each level, a part of her memory is unlocked and therefore reveals parts of her story. Interactable NPCs also help provide parts of her story and memories, as well as collecting items.

***

# Gameplay

## Player Controls
* A - Move Backward
* D - Move Forward
* Spacebar - Jump
* Left-Click (only on NPCs) - Talk

* Player movement and control should feel smooth and easy.
* The player cannot attack, and must navigate the environment by utilising platforms to avoid monsters.
* The player walks over items to collect them.

## Monsters
Monsters are AI-controlled characters who will attack the player. As the player cannot attack, these monsters cannot be killed, only avoided. There are two main types of monster - the first are stationary and attack the player if they get too close, the second move in a set path from side to side and will attack the player if they enter the monster's patrolling area. Like the player, they can move left and right, but they cannot jump onto platforms.
Each level will have a "boss" towards the end of the level, which is generally a larger monster with a more complicated AI behaviour, such as charging at the player if they enter its line of sight. Only by getting past the boss can the player reach the end.

## NPCs
NPCs are found occasionally within levels. Upon clicking on them, the Player can talk to the NPC, who will provide hints/add detail to the overarching story. Small speech bubbles of text will pop up, but these encounters are not interactable (i.e. the player cannot talk back to them). Talking to them is not required. They cannot be killed.

## Items
The player can collect items that are scattered throughout levels, which contribute to the story. Items will hover in place and disappear when they are collected. The more items collected in the level, the clearer the end "cutscene" will be once the level is completed. Failing to collect these items will result in certain words/parts of the picture being blurred out and unreadable, symbolic of the Girl failing to remember aspects about her past.

## UI
The UI will be minimal and not invasive to allow for more viewing space, and so the player is focused on the scene. It will display the player's health bar (_top left?_) and a simple indicator of the number of items collected in the level (_top right?_).

## Level Design
Each level is directly tied to a 10 year period (approximately) in the Girl's life, and playing the level is representative of her reliving these memories of that period of her life. Only the first level will be created as a prototype.

There will be a soft black vignette around the screen that will slowly creep inwards to provide a sense of urgency. It works on a timer (approx. 3 minutes), and the player must start again from the beginning of the level if the screen blacks out and the timer runs out. 

### Level 1 - Ages 0 - 10
* Features a small introduction period to get the player used to the mechanics
* Setting: The Girl's Home
* NPC: Parents / Siblings?
* Items: Childhood toys

***

# Visual Target
The game will place an emphasis on the beautiful visuals and the story as opposed to the gameplay. It will be artistic and atmospheric. 

Artistic inspiration has been drawn mainly from [Deemo](https://itunes.apple.com/us/app/deemo/id700637744?mt=8), but other sources of inspiration include:
* Dice Tsutsumi / Tonko House
* [Hollow Knight](https://store.steampowered.com/app/367520/Hollow_Knight/)
* [SpaceTone](https://store.steampowered.com/app/865870/SpaceTone/)
* [Forgotten Anne](https://store.steampowered.com/app/542050/Forgotton_Anne/)
* [DARQ](https://store.steampowered.com/app/433550/DARQ/)
* [Oxenfree](https://store.steampowered.com/app/388880/Oxenfree/)
* [INSIDE](https://store.steampowered.com/app/304430/INSIDE/)

The Art Style page can be found [here](https://github.com/Aenathema/IRememberGame/wiki/Art-Style).

The Pinterest board can be found [here](https://pin.it/m5jahk7l7qe3jq).

***

# Five Minute Experience

When the game begins, the player is immediately thrown into the first level. A The player finds the girl in an open garden with empty space to her right, encouraging the player to move to the right in typical 2D platformer fashion. Here, the player encounters an NPC (family/imaginary friend) which will start to introduce story and guide the player towards their objective and begin to introduce the game mechanics. As the player advances, they will encounter a door to a house, where the level's platforming begins. The vignette around the screen will get slightly darker to signal that the timer has started. The level will be composed of rooms in a house and begin with lower, longer platforms and will be structured to help teach the player about the nature of the monsters in a safe environment. As the player progresses through the level, these platforms become more challenging and the monsters more tricky to escape from. The player will want to continue playing the game to see what lies at the end of the level, to see what the significance of the items are and to learn more about the story from the NPCs they will encounter during this first level.

***

# Features

How the player will interact with in-game assets:
* Player may interact with NPCs which give hints when player is stuck, or may optionally add detail to the story. Players can also collect items which contribute to the story, revealing parts of a picture to the player to represent the character's memory, therefore allowing the protagonist to remember her past faster.

The workings and function of interactable items:
* Players are able to click on NPCs to interact with them using left click, which will then allow NPCs to bring up dialogue to give hints to the player. Players may collect items by walking over to it, which sends the item to their inventory of collected items (displayed in UI). Monsters will be able to attack the player and decrease the player's health but the player is unable to attack, only avoid.

What type of assets will be present:
* Monsters, Character, Platforms, Items, NPCs.

What the visual target for this team is, with examples:
* Similar visuals to Deemo. Artistic and atmospheric.

NPC behaviour, AI, attacks, abilities, and speech:
* NPCs can only display information through speech dialogue. Monsters can attack the player.