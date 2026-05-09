# Bounce Ball

Bounce Ball is a 2D Java platform game built with Swing. It includes a main menu, multiple levels, enemies, collectibles, pause flow, and simple UI overlays.

## Repository

- [BounceBall_Game](https://github.com/ilovectg/BounceBall_Game)

## Features

- Main menu with Play, Options, and Quit actions
- Player movement, jumping, and platforming mechanics
- Enemies, spikes, potions, cannons, and projectiles
- Pause, game over, and level completed screens
- Tile-based level loading with scrolling gameplay

## Controls

- `Enter` - Start the game from the menu
- `A` - Move left
- `D` - Move right
- `Space` - Jump
- `Esc` - Pause or resume during gameplay
- `Backspace` - Return to the main menu

## How to Run

1. Open the project in Eclipse or another Java IDE.
2. Make sure the `src` folder is on the build path.
3. Run `main.MainClass`.

## Project Structure

- `src/main` - Game bootstrap, window, and panel classes
- `src/gamestates` - Menu and gameplay state logic
- `src/entities` - Player and enemy classes
- `src/objects` - Level objects like spikes, cannons, potions, and projectiles
- `src/levels` - Level loading and management
- `src/ui` - Buttons and overlays
- `src/utilz` - Constants, helpers, and save/load utilities
- `res` - Game assets and level resources

## Notes

- The entry point is `main.MainClass`.
- Assets and level data are stored in `res`.
