# UI Overview

## Table of Contents
- [Workflow of Menus](#workflow-of-menus)
- [HUD Analysis](#hud-analysis)
- [Sprite Sheet of UI Elements](#sprite-sheet-of-ui-elements)

---

## Workflow of Menus

This section explains how the different menus and screens are connected during the gameplay experience.

### Intro Screen
- **Description:**  
  This is the first screen players see. It shows the *Super Mario Bros* logo and lets you choose between playing solo or with a friend.  
- **Options:**  
  - `1 PLAYER GAME`  
  - `2 PLAYER GAME`  
- **Image:**  
  ![Intro Screen](https://upload.wikimedia.org/wikipedia/en/0/03/Super_Mario_Bros._box.png)

_Super Mario Bros 1. Cover_

---

### High Scores Screen
- **Description:**  
  Displays the top scores, so players can compare how well they did.  
- **Key Features:**  
  - Shows initials and scores of the top players.  
  - It automatically shows up after you lose all your lives.  
- **Image:**  
  
![Start game](https://github.com/user-attachments/assets/d3b93c96-a1fe-462a-8d53-b11746beb668)

_Super Mario Bros. High Score_

---

### In-Game Screen (Active HUD)
- **Description:**  
  This is the main gameplay screen where you control Mario. The HUD shows important information like score, coins, and remaining time.  
- **How to Access:**  
  - Appears right after selecting a game mode from the intro screen.
- **Image:**

![NES_Super_Mario_Bros](https://github.com/user-attachments/assets/e5ff01f0-4948-4eaa-a96f-1cad88bfbed6)

_Super Mario Bros. HUD example_

---

### End Game Screen (Game Over)
- **Description:**  
  Shows up after all lives are lost or after completing the game.  
- **Main Text:** `GAME OVER`  
- **Options:**  
  - Sends you back to the intro screen.  
- **Image:**  

![Game over](https://github.com/user-attachments/assets/13663fc3-dc6c-4b96-baab-808f542bddd2)

_Super Mario Bros. Game Over_

---

### End Game Screen (Victory)
- **Description:**  
  Appears after the player completes the final level (8-4), defeats Bowser, and rescues Princess Peach.  
- **Main Text:** `THANK YOU MARIO! YOUR QUEST IS OVER!`  
- **Options:**  
  - "Continue": Option to restart the game from the beginning.

  - "Exit": Option to return to the intro screen or title screen. 
- **Image:**  
![Finish game](https://github.com/user-attachments/assets/9ee8e1c3-a08c-4ab4-9a30-6e0fe1d5563e)

_Super Mario Bros. End Game_

---

## HUD Analysis

The HUD (Heads-Up Display) shows important information to the player while playing. Here’s a breakdown of each part:

| Element            | Description                                                      | Visual Example                                   |
|--------------------|------------------------------------------------------------------|-------------------------------------------------|
| **Score**          | Shows the player’s total score, which increases by defeating enemies, collecting coins, and finishing levels. | ![Score](https://example.com/score-ui.png)       |
| **Coins**          | Displays how many coins have been collected. Every 100 coins give an extra life. | ![Coins](
![Coins](https://github.com/user-attachments/assets/ad12058c-8382-4915-92a4-caae2226c878)       |
| **World**          | Shows the current world and level (e.g., `1-1`, `2-3`).            | ![World](https://example.com/world-ui.png)       |
| **Time**           | A countdown timer showing how much time is left to finish the level. | ![Time](https://example.com/time-ui.png)         |
| **Power-up State** | Shows Mario’s current power-up (Small, Super, or Fire Mario).     | ![Power-up](https://example.com/powerup-ui.png)  |

---

## Sprite Sheet of UI Elements

This section shows all UI components such as fonts, buttons, bars, and icons used in the game.

### Typography (NES Classic Font)
- **Description:**  
  The pixelated font used across all menus and in-game UI.  
- **Sprite Sheet:**  
  ![Typography Sprite](https://example.com/typography-sprite.png)

---

### Buttons & Icons
- **Buttons:**  
  - Start / Select  
  - Directional arrows  
- **Icons:**  
  - 🌟 Power-Ups  
  - 🍄 Super Mushroom  
  - 🔥 Fire Flower  
- **Sprite Sheet:**  
  ![Buttons and Icons](https://example.com/buttons-icons-sprite.png)

---

### Bars & HUD Elements
- **Key Elements:**  
  - Time bar  
  - Coin counter  
  - Score bar  
- **Sprite Sheet:**  
  ![HUD Elements Sprite](https://example.com/hud-elements-sprite.png)

---

### Full UI Sprite Sheet Download
🔗 [Download Full UI Sprite Sheet (PNG)](https://example.com/full-ui-spritesheet.png)

---

<table>
  <tr>
    <td>
      Go <a href="https://github.com/MrSant8/SuperMarioBros-NES/wiki/UI">Up</a> or Return <a href="https://github.com/MrSant8/SuperMarioBros-NES/wiki">Home</a>
      <br><br>
      <em>Disclaimer:</em>  
      We do not own any of the information or images used in this wiki. All content related to <strong>Super Mario Bros</strong> is the property of Nintendo. This content is used here strictly for educational purposes and non-commercial projects.
    </td>
  </tr>
</table>