# Endgame (Gravity Snail: Homecoming)

A 2D gravity-shifting puzzle platformer written in C using the SDL2 library, developed as a team project (6 developers) at Innovation Campus of NTU "KhPI".

## Gameplay & Screenshots

![Gameplay Demo](docs/gameplay.gif)

| Main Menu | Gameplay | Settings (Music & SFX) |
| :---: | :---: | :---: |
| ![Main Menu](docs/menu.png) | ![Gameplay](docs/gameplay.png) | ![Settings](docs/settings.png) |

## Key Features

- **Gravity-Shifting Platforming:** Flip gravity to navigate obstacles, collect coins, and complete tile-based levels against a timer.
- **Level Selection & Game States:** Full game loop with Main Menu, Level Select, Pause overlay, Settings menu, Victory, and Game Over screens.
- **Audio System:** Background music and sound effects powered by `SDL2_mixer` with independent **Music** and **SFX** volume controls.
- **Pure C Architecture:** Modular codebase separated into headers (`inc/`), gameplay/UI sources (`src/`), and assets (`resource/`), built via `Makefile`.

## My Contribution

As part of a 6-person team, I worked on:
- Implementing and tuning level maps.
- Building the main menu and UI screens.
- Developing the settings menu, including separating volume controls for **Music** and **SFX**.

## Tech Stack

| Component | Technology |
| :--- | :--- |
| Language | C |
| Graphics & Audio | SDL2 |
| Build System | Clang, Make |
| Target Platform | Linux (Ubuntu) |

## Project Structure

```text
endgame/
├── docs/               # Screenshots and gameplay demo
├── inc/                # Header files (.h)
├── src/                # Source files (.c)
│   ├── gui/            # GUI components
│   ├── level/          # Level loading & logic
│   ├── app.c           # App initialization & SDL setup
│   ├── main.c          # Main game loop & state machine
│   ├── menu.c          # Main menu logic
│   ├── player.c        # Player movement & collisions
│   ├── settings.c      # Settings & audio controls
│   ├── ui.c            # In-game UI & overlays
│   └── utilities.c     # Helper functions
├── resource/           # Assets (audio, images, level maps, font)
└── Makefile            # Build configuration
```

## Build & Run (Ubuntu)

### 1. Install dependencies
```bash
sudo apt update
sudo apt install clang make libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev
```

### 2. Clone the repository
```bash
git clone https://github.com/rflx747/endgame.git
cd endgame
```

### 3. Build and launch
```bash
make
./endgame
```