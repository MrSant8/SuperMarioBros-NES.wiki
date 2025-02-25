- Narrative structure: Description of the background storyline for the game
- Analysis of each level: difficulty, items/power-ups/enemies/bosses. Collision layout.
- Gameplay: Describe the mechanics of how the player plays the game. What rules
does the game implement? What objects need to be defined, what events need to be
raised, and what actions are fired for each event? It may be helpful to break the
objects into subcategories: player characters, non-player characters, room objects
(walls, doors), scoring/health objects (treasure, fuel pellets, first aid kits), controller
objects, etc.
- Controls: Describe the user controls and how these relate to user actions
(keyboard/mouse/gamepad)

## Narrative structure
Super Mario Bros has a simple but effective narrative. The story develops through gameplay and level design. The essential elements of the storytelling are:

- Implicit Narrative: Although there are no cinematics and extensive dialogue, the story develops through level progression and the character’s challenges. The main mission is to rescue Princess Peach from Bowser which is understood by the game's structure and the fights against the enemies. 

<img src="https://github.com/user-attachments/assets/cc034211-90d9-4a7a-bf7a-e10f5a94fee4" width="300">

_Super Mario Bros. Mario fighting against Bowser_


- Level Design: As the players progress, the levels become progressively more difficult. The first level is designed so that the players intuitively learn Mario's mechanics without the need for explicit instructions. This allows gameplay and narrative to integrate naturally.

![background](https://github.com/user-attachments/assets/93304d1d-85d7-452c-8866-e5e5520780d5)
_Super Mario Bros 1. World 1-1_

- Progression and Atmosphere: The different levels and worlds introduce new challenges and themes, reflecting Mario's journey through the Mushroom Kingdom to rescue the princess.

<img src="https://github.com/user-attachments/assets/2f654953-e070-49fe-90b9-05f2adef5fcd" width="300">

_Super Mario Bros 1. Aquatic World_

- Rewards and Missions: Each time the players complete a castle, they discover that the princess is in another one. This creates a constant motivation and reinforces the urgency of rescuing her.

<img src="https://github.com/user-attachments/assets/83b1adb7-f567-48b9-8f9d-67a8916b7958" width="300">

_Super Mario Bros 1. The message of the castle: the mission is not over_

## Analysis of each level
All the analysis is in this section are from World 1-1.

### Difficulty
Level 1-1 is designed to introduce players to the game mechanics and is relatively easy. It has a low difficulty to help players learn basic controls, like jumping, running, and interacting with blocks. 

### Enemies
|**Sprite**     |**Name**      | **Points earned**     | **Damage**     |
|-----|-----|-----|-----|
| ![Goomba_SMB_sprite](https://github.com/user-attachments/assets/b8b59092-a951-4a8f-8110-9a0740b6c300) |   Goomba  |   100  |   1 life |
|![SMB_Koopa_Troopa_sprite](https://github.com/user-attachments/assets/f583d320-c823-452d-8db1-207bf5164a4e)  |   Koopa Troopa  |   100  |   1 life |

### Items
|**Sprite**     |**Name**      | **Points value**     | **Description**     |
|-----|-----|-----|-----|
| ![1-Up_Mushroom_SMB_sprite](https://github.com/user-attachments/assets/c8184d7c-c3ea-4220-a5fc-fafef2fdd664) |   1 up Mushroom|   0 points|  Collecting it gives the player an extra life |
| ![Coin_SMB_sprite](https://github.com/user-attachments/assets/fced40fc-a247-4ed3-a7e5-f5fce594db0e) |   Coin  |   200 points  |   Player can collect 100 of these to obtain an extra life |
| ![Fire_Flower_SMB_sprite](https://github.com/user-attachments/assets/3e63635f-f333-4d63-a823-75c64405e187) |   Fire Flower  |   1000 points |   It allows the player to throw fireballs temporarily |
| ![Starman_SMB_sprite](https://github.com/user-attachments/assets/905c0372-cd5d-401e-9588-c9d0bd4606be) |   Starman  |   1000 points |   It grants the player temporary invincibility |

### Collision layout
|**Sprite**     |**Name**      | **Description**     |
|-----|-----|-----|
|![suelo](https://github.com/user-attachments/assets/84431681-951c-4ff7-8a7b-07747e849a15) |  Floor (Brown)|  The floor is where Mario moves and walks.|
| ![escaleras azules](https://github.com/user-attachments/assets/53d8cab2-91d8-4970-bef4-79e4965a9d0a)|  Floor (Bluish)  |   The floor is where Mario moves and walks. It found in underground.  |
|![plataforma](https://github.com/user-attachments/assets/96585496-64c0-4bca-9d6f-05cb2d17e78c) |  Platform (Brown)  |    These platforms are areas where Mario can jump and walk, but they are suspended in the air. |
| ![paredes azules](https://github.com/user-attachments/assets/0012aa46-1b7c-4557-97c5-7709081667a5)|   Platform or wall(Bluish) | These platforms are areas where Mario can jump and walk, but they are suspended in the air. It found in underground. |
| ![escaleras](https://github.com/user-attachments/assets/5d8d3a75-8cd9-4395-8ed2-31fb91f83264)|   Stair Block | A block that forms a staircase pattern, allowing Mario to climb to higher platforms or areas. |
| ![pipe](https://github.com/user-attachments/assets/33b1865b-bf8a-4491-aa48-587e0466a2aa)|   Pipe | A cylindrical structure that Mario can enter to travel between different areas or hidden sections of the level. |
|![bloque sorpresa](https://github.com/user-attachments/assets/cd28ac49-141d-469f-81b2-7790b60ed76e) |   Question Block|  A block with a question mark that, when hit from below, releases coins, power-ups, or other items. |

## Gameplay

*Super Mario Bros.* (1985) features straightforward yet highly effective mechanics. The player takes on the role of Mario (or Luigi in two-player mode) and progresses through a series of levels, overcoming obstacles, defeating enemies, and collecting power-ups. The core mechanics can be broken down into key actions, objects, and events:

### Mechanics:
- **Player Movement:** The player uses directional controls to move Mario left and right. Mario can jump, duck, and run to avoid enemies and obstacles. 
- **Jumping:** Jumping is a fundamental action in the game, allowing Mario to navigate platforms, avoid enemies, and break blocks. The jump height is influenced by how long the jump button is held down.
- **Power-ups:** Mario can obtain power-ups like mushrooms (to become bigger), fire flowers (to shoot fireballs), and stars (for invincibility).
- **Enemy Interaction:** Mario can defeat enemies by either jumping on them or using fireballs if powered up. If Mario comes into contact with an enemy or falls into a pit, he loses a life.
- **Coins:** Coins are scattered throughout each level. Collecting 100 coins grants Mario an extra life.
- **Timer:** Each level has a time limit. If the timer runs out, Mario loses a life. Players must complete the level before the timer expires.
- **End of Level:** Each level ends with a flagpole that Mario must reach to complete the stage. The higher Mario jumps on the flagpole, the more points are awarded.
  
### Objects & Events:
- **Player Characters:** Mario and Luigi are the main playable characters. They can be powered up with mushrooms, fire flowers, and more.
- **Non-Player Characters (NPCs):** Enemies such as Goombas, Koopa Troopas, and Piranha Plants serve as obstacles. Some enemies can be defeated, while others require careful evasion.
- **Room Objects:**
  - **Platforms:** Areas Mario can walk or jump on.
  - **Pipes:** Can be used to travel to different areas or hidden rooms.
  - **Blocks:** Contain items like coins or power-ups.
- **Scoring/Health Objects:** Coins, mushrooms, and fire flowers are items that influence the score and Mario's health.
- **Events:**
  - **Player Jump Event:** Triggers the player's jump, adjusting vertical velocity.
  - **Enemy Collision Event:** When Mario collides with an enemy, he either defeats the enemy or loses a life.
  - **Item Collection Event:** When Mario collects power-ups or coins, he gains corresponding benefits.
  - **End Level Event:** When Mario reaches the flagpole, this event triggers level completion.

---

## Controls

*Super Mario Bros.* supports both keyboard and gamepad controls. The basic controls allow the player to perform key actions like movement, jumping, and using power-ups:

### Keyboard Controls (for PC):
- **Arrow Keys:**
  - **Left/Right Arrow:** Move Mario left or right across the screen.
  - **Down Arrow:** Duck. Useful for avoiding low-hanging obstacles and enemies.
  - **Up Arrow:** Enter pipes or climb certain areas.
  
- **Spacebar:** 
  - **Jump:** Press to make Mario jump. Hold longer to jump higher.
  
- **X Key (or equivalent):**
  - **Run (if held down):** Makes Mario run faster, useful for jumping longer distances and defeating enemies.
  
- **Z Key (or equivalent):**
  - **Fire (if powered up):** Shoot fireballs when Mario has the Fire Flower.

- **P Key:** 
  - **Pause:** Pauses the game.

- **Enter Key:** 
  - **Start Game or Resume:** Starts or unpauses the game.

---

### Gamepad Controls:
- **D-pad/Left Stick:** 
  - **Left/Right:** Move Mario left and right.
  - **Down:** Duck.
  - **Up:** Enter pipes or climb.

- **A Button:** 
  - **Jump:** Press to make Mario jump.
  
- **B Button (or X):** 
  - **Run (if held down):** Mario runs faster.

- **Y Button (or equivalent):** 
  - **Fire (if powered up):** Shoot fireballs.

- **Start Button:** 
  - **Start/Pause:** Start the game or pause the action.

---
<table>
  <tr>
    <td>
      Go <a href="https://github.com/MrSant8/SuperMarioBros-NES/wiki/Design">Up</a> or Return <a href="https://github.com/MrSant8/SuperMarioBros-NES/wiki">Home</a>
      <br><br>
    We don't own any of the information or images of this wiki. Last Resort and all of the content used for the wiki is property of SNK. Every piece of  content is used and can be used by anyone for non-commercial projects.
    </td>
  </tr>
</table>
