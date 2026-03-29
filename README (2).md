# 🎮 Bounce Ball Game

A fast-paced **2D platformer game** built with **Java Swing**, where you control a bouncing ball through challenging levels filled with obstacles, power-ups, and enemies.

> **Academic Project** | SE 2112 – Software Project Lab-1  
> Noakhali Science and Technology University (NSTU)

---

## 📸 Screenshots

| Main Menu | Level 1 | Paused |
|-----------|---------|--------|
| ![Main Menu](docs/screenshots/main_menu.png) | ![Level 1](docs/screenshots/level1.png) | ![Paused](docs/screenshots/paused.png) |

---

## ✨ Features

- 🏃 **Smooth Ball Controls** – Move left, right, and jump using arrow keys
- 🗺️ **Multiple Levels** – Tile-based level design with increasing difficulty
- 💥 **Obstacles & Enemies** – Spikes, moving platforms, and cannon projectiles
- 🧪 **Power-ups** – Blue & Red potions that restore health and boost jump height
- 🛢️ **Interactive Objects** – Barrels and boxes react on contact
- 🔫 **Cannon System** – Cannons fire continuous vertical projectiles
- 🏆 **Scoring System** – Earn points by collecting items and completing objectives
- ⏸️ **Pause & Resume** – Pause anytime; game state is preserved
- 🔁 **Replayability** – Loops back to Level 1 after completing all levels
- 🎨 **Sprite Atlas Rendering** – 48-tile sprite atlas for visually diverse environments

---

## 🕹️ How to Play

| Key | Action |
|-----|--------|
| `←` Arrow | Move Left |
| `→` Arrow | Move Right |
| `↑` Arrow | Jump |
| `ESC` | Pause / Resume |

**Goal:** Navigate the ball through each level, collect power-ups, avoid obstacles, and reach the exit!

---

## 🚀 Getting Started

### Prerequisites

- Java JDK **8 or higher**
- Eclipse IDE (recommended) or any Java IDE

### Installation & Run

```bash
# 1. Clone the repository
git clone https://github.com/your-username/BounceBallGame.git

# 2. Open in Eclipse
File → Import → Existing Projects into Workspace → Select the cloned folder

# 3. Run the project
Right-click on Main.java → Run As → Java Application
```

> **Note:** Make sure the `assets/` folder is in the project root, as the game loads sprites and tile maps from there.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Java** | Core programming language |
| **Java Swing** | GUI framework for rendering |
| **Eclipse IDE** | Development environment |

---

## 📁 Project Structure

```
BounceBallGame/
├── src/
│   ├── main/          # Main entry point & game loop
│   ├── entities/      # Player, enemies, objects
│   ├── levels/        # Level loading & management
│   ├── ui/            # Menus, HUD, pause screen
│   └── utils/         # Helper classes, constants
├── assets/
│   ├── sprites/       # Player & enemy sprite sheets
│   ├── tiles/         # Tile atlas (48 tiles)
│   └── audio/         # Sound effects (if any)
├── docs/
│   └── ProjectReport.pdf
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🎯 Game Flow

```
Start Game
    ↓
Main Menu (Play / Options / Quit)
    ↓
Level 1 → Level 2 → Level 3 → Level 4 → Level 5
    ↓                                        ↓
Collect items, avoid obstacles          All levels done?
    ↓                                        ↓
Level Complete!                      → Restart from Level 1
```

---

<p align="center">Made with ❤️ for SE 2112 – Software Project Lab-1 | NSTU</p>
