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



<table>
  <tr>
    <td>
      Go <a href="https://github.com/MrSant8/SuperMarioBros-NES/wiki/Design">Up</a> or Return <a href="https://github.com/MrSant8/SuperMarioBros-NES/wiki">Home</a>
      <br><br>
    We don't own any of the information or images of this wiki. Last Resort and all of the content used for the wiki is property of SNK. Every piece of  content is used and can be used by anyone for non-commercial projects.
    </td>
  </tr>
</table>
