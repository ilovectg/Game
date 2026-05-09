# Bounce Ball

Bounce Ball is a 2D Java platform game built with AWT/Swing. The project includes a main menu, gameplay, pause flow, level progression, enemies, objects, and basic UI overlays.

GitHub Repository: [BounceBall_Game](https://github.com/ilovectg/BounceBall_Game)

## Features

- Main menu with play, options, and quit actions
- - Player movement, jumping, and basic combat/platform mechanics
  - - Enemy and object management
    - - Pause, game over, and level completed overlays
      - - Tile-based level loading and scrolling camera
       
        - ## Controls
       
        - - `Enter` - Start the game from the menu
          - - `A` - Move left
            - - `D` - Move right
              - - `Space` - Jump
                - - `Esc` - Pause or unpause during gameplay
                  - - `Backspace` - Return to the main menu
                   
                    - ## How To Run
                   
                    - 1. Open the project in Eclipse or another Java IDE.
                      2. 2. Make sure the `src` folder is on the build path.
                         3. 3. Run `main.MainClass`.
                           
                            4. ## Project Structure
                           
                            5. - `src/main` - Game bootstrap, window, and panel classes
                               - - `src/gamestates` - Menu and gameplay state logic
                                 - - `src/entities` - Player and enemy classes
                                   - - `src/objects` - Level objects such as spikes, cannons, potions, and projectiles
                                     - - `src/levels` - Level loading and management
                                       - - `src/ui` - Buttons and overlays
                                         - - `src/utilz` - Constants, helpers, and save/load utilities
                                           - - `res` - Game assets and level resources
                                            
                                             - ## Notes
                                            
                                             - - The project entry point is `main.MainClass`.
                                               - - Existing levels and assets are stored under `res`.
                                                 - 
