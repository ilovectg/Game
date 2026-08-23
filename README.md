# 🎮 Bounce Ball

### A 2D Java Platform Game Built from Scratch

<p align="center">
  <img src="https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Game-2D%20Platformer-6A5ACD?style=for-the-badge" alt="2D Game"/>
  <img src="https://img.shields.io/badge/GUI-Java%20Swing-5382A1?style=for-the-badge" alt="Java Swing"/>
  <img src="https://img.shields.io/badge/Status-Completed-2E8B57?style=for-the-badge" alt="Status"/>
</p>

<p align="center">
  <b>A Java-based 2D platform game featuring player movement, enemies, obstacles, projectiles, collectibles, multiple levels, and state-driven gameplay.</b>
</p>

---

## 🕹️ About the Game

**Bounce Ball** is a 2D platform game developed in Java from scratch.

The game focuses on building a complete desktop game architecture rather than relying on an external game engine. It includes a custom game loop, player movement, collision handling, enemies, interactive objects, level management, game states, and a graphical user interface.

The project was built to explore how the different systems of a 2D game work together:

```text
                  🎮 GAME
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
     Player        World       Game State
        │            │            │
        ▼            ▼            ▼
   Movement       Levels       Menu/Pause
   Jumping        Tiles        Playing
   Collision      Objects      Game Over
        │            │            │
        └────────────┼────────────┘
                     ▼
                Game Loop
                     │
                     ▼
                 Rendering
```

---

# ✨ Features

### 🧍 Player System

* Left and right movement
* Jumping and gravity
* Collision detection
* Health/life management
* Interaction with the game environment

### 👾 Enemies

* Multiple enemy entities
* Enemy movement
* Collision interaction
* Damage handling

### 💥 Combat & Hazards

* Projectiles
* Cannons
* Spikes
* Environmental hazards
* Collision-based damage

### 🧪 Interactive Objects

* Potions
* Collectible objects
* Interactive level elements

### 🗺️ Level System

* Tile-based environments
* Multiple levels
* Level-specific layouts
* Level progression

### 🎛️ Game States

The game separates different gameplay states such as:

```text
MENU
  │
  ▼
PLAYING
  │
  ├──────► PAUSE
  │
  ├──────► GAME OVER
  │
  └──────► LEVEL COMPLETED
```

This keeps game logic organized and makes the application easier to extend.

---

# 🧩 Game Architecture

The project follows a modular structure where different responsibilities are separated into dedicated packages.

```text
                         ┌───────────────┐
                         │  Game Engine  │
                         └───────┬───────┘
                                 │
                ┌────────────────┼────────────────┐
                ▼                ▼                ▼
         ┌────────────┐   ┌────────────┐   ┌────────────┐
         │ GameStates │   │  Entities  │   │   Levels   │
         └─────┬──────┘   └─────┬──────┘   └─────┬──────┘
               │                │                │
               ▼                ▼                ▼
            Menu             Player           Level Data
            Pause            Enemies           Tile Map
            Playing          Objects           Level Manager
            Game Over
               │                │                │
               └────────────────┼────────────────┘
                                ▼
                         ┌─────────────┐
                         │  Rendering  │
                         └─────────────┘
```

---

# 🏗️ Project Structure

```text
BounceBall_Game/
│
├── src/
│   │
│   ├── main/
│   │   └── Application Entry Point
│   │
│   ├── gamestates/
│   │   └── Menu / Playing / Pause / Game Over
│   │
│   ├── entities/
│   │   └── Player / Enemies / Character Logic
│   │
│   ├── objects/
│   │   └── Potions / Cannons / Projectiles / Spikes
│   │
│   ├── levels/
│   │   └── Level Management & Level Data
│   │
│   ├── ui/
│   │   └── Game Interface Components
│   │
│   └── utilz/
│       └── Utility & Helper Classes
│
├── res/
│   └── Game Assets & Resources
│
├── .gitignore
├── .classpath
├── .project
└── README.md
```

---

# 🎯 Gameplay Systems

## 🏃 Player Movement

The player can move through the environment using keyboard controls.

The movement system handles:

```text
Input
  ↓
Movement
  ↓
Gravity
  ↓
Collision Detection
  ↓
Position Update
  ↓
Rendering
```

---

## 🧱 Collision Detection

Collision detection is essential to the gameplay.

It is used for interactions between:

* Player ↔ Platforms
* Player ↔ Enemies
* Player ↔ Spikes
* Player ↔ Projectiles
* Player ↔ Collectibles
* Enemies ↔ Environment

This allows the game world to behave as an interactive environment rather than a static scene.

---

# 👾 Entities

The `entities` package contains the primary game characters.

```text
Entities
   │
   ├── 🧍 Player
   │
   └── 👾 Enemies
```

Each entity maintains its own state, movement, position, and interaction logic.

---

# 🧰 Interactive Objects

The `objects` package contains objects that interact with the player or environment.

```text
Objects
   │
   ├── 🧪 Potions
   ├── 💣 Projectiles
   ├── 🔫 Cannons
   └── ⚠️ Spikes
```

These objects add variety to the gameplay and introduce additional collision scenarios.

---

# 🗺️ Level System

The game uses a level-based structure to separate world data from gameplay logic.

```text
Level
 │
 ├── Tile Map
 ├── Player Spawn
 ├── Enemies
 ├── Objects
 └── Environment
```

This approach makes it possible to introduce new levels without rewriting the entire game system.

---

# 🔄 Game Loop

At the heart of the game is the continuous game loop.

```text
          ┌──────────────────────┐
          │       START          │
          └──────────┬───────────┘
                     ▼
             ┌──────────────┐
             │ Read Input   │
             └──────┬───────┘
                    ▼
             ┌──────────────┐
             │ Update Game  │
             └──────┬───────┘
                    ▼
             ┌──────────────┐
             │   Collisions │
             └──────┬───────┘
                    ▼
             ┌──────────────┐
             │   Render     │
             └──────┬───────┘
                    │
                    └──────────────► Repeat
```

The loop continuously updates the game world and renders the latest state to the screen.

---

# 🎮 Controls

| Action        | Key                 |
| ------------- | ------------------- |
| ⬅️ Move Left  | `A` / `←`           |
| ➡️ Move Right | `D` / `→`           |
| ⬆️ Jump       | `W` / `↑` / `Space` |
| ⏸️ Pause      | `ESC`               |

> If the current key mapping differs from the table above, update this section according to the actual implementation.

---

# 🛠️ Technology Stack

<p align="center">

<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Java%20Swing-5382A1?style=flat-square"/>
<img src="https://img.shields.io/badge/OOP-6A5ACD?style=flat-square"/>
<img src="https://img.shields.io/badge/Game%20Loop-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/Collision%20Detection-2E8B57?style=flat-square"/>

</p>

### Core Technologies

* **Java**
* **Java Swing**
* **Object-Oriented Programming**
* **Event-Driven Programming**
* **2D Graphics**
* **Game Loop Architecture**
* **Collision Detection**
* **File & Resource Management**

---

# 🚀 Getting Started

## Prerequisites

Make sure you have:

* Java Development Kit installed
* A Java-compatible IDE such as IntelliJ IDEA or Eclipse
* Git

---

## 📥 Clone the Repository

```bash
git clone https://github.com/ilovectg/BounceBall_Game.git
```

```bash
cd BounceBall_Game
```

---

## ▶️ Run the Game

Open the project in your preferred Java IDE and run the application's main class.

The project contains its resources under:

```text
res/
```

Make sure the resource directory remains available when running the game.

---

# 🧠 What I Learned

Building this game provided hands-on experience with:

### Java

* Object-Oriented Programming
* Classes and inheritance
* Encapsulation
* Interfaces
* Package organization

### Game Development

* Game loops
* Real-time input handling
* Rendering
* Player physics
* Gravity
* Collision detection
* Entity management
* Level management

### Software Architecture

* Modular package design
* Separation of responsibilities
* State-based application design
* Reusable game components

---

# 🔮 Future Improvements

* [ ] Add sound effects and background music
* [ ] Add more levels
* [ ] Add boss battles
* [ ] Add save/load functionality
* [ ] Add particle effects
* [ ] Improve enemy AI
* [ ] Add configurable controls
* [ ] Add difficulty levels
* [ ] Add settings menu
* [ ] Add achievements
* [ ] Add polished animations
* [ ] Improve UI/UX

---

# 📌 Project Status

```text
🟢 Core Game Engine      Completed
🟢 Player System         Completed
🟢 Enemy System          Completed
🟢 Level System          Completed
🟢 Game States           Completed
🟢 Interactive Objects   Completed
🟢 Collision System      Completed
```

---

# 👨‍💻 Author

## Sadia Nur Safa

Java Developer • Software Engineering • Game Development

<p align="left">
  <a href="https://github.com/ilovectg">
    <img src="https://img.shields.io/badge/GitHub-ilovectg-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

---

<p align="center">

### 🎮 Build. Play. Learn.

⭐ If you enjoyed exploring this project, consider giving it a star!

</p>
