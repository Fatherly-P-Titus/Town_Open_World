# Town_Open_World

An isometric town exploration game written in Python with Pygame. Create a character and explore a town of three districts: Upstate, Town Central and Downtown.

**Status:** test build. Most features have not yet been fully tested.

## Features

- Character creation: name, gender, skin tone and clothes
- Walk, run, jump, crouch and crawl
- Day and night cycle with lit windows and street lights
- Traffic, resident car owners and townspeople with daily routines
- Landmark discovery, saving and autosave

## Requirements

- Python 3.13
- Pygame 2.5 or newer, below 3 (installed from `requirements.txt`)

## Run the game (Windows)

Open a command window in this folder, then run:

```
py -3.13 -m pip install -r requirements.txt
py -3.13 main.py
```

## Controls

| Key | Action |
|---|---|
| W A S D / arrow keys | Move |
| Shift | Run |
| Space | Jump |
| C | Crouch on/off |
| Z | Crawl on/off |
| Mouse wheel, + / - | Zoom |
| T | Skip 3 hours |
| F3 | Show collision outlines |
| Esc | Pause menu |

## Project layout

```
main.py        Start here
config.py      Settings (window size, speeds, day length)
engine/        Rendering, movement, traffic, townspeople, saving
world/         Town map
ui/            Menus and character creation
tests/         Automated tests
assets/        Sprites, created as the game runs
```

## Saved files

- `save.json` holds your character and progress.
- `player.json` remembers your last character choices.

## Custom artwork

A PNG in `assets/` with the same name and size replaces the code-drawn sprite. Player character artwork is not supported yet. Delete a PNG to restore the original.

## Tests

```
py -3.13 -m unittest tests.test_m01
```

These cover only coordinate conversion and the camera.

## Build an .exe

```
py -3.13 -m pip install pyinstaller
py -3.13 -m PyInstaller --onefile --windowed --name TownOpenWorld main.py
```

The program is created in `dist/`. This build does not include custom artwork from `assets/`.

## Known limitations

- No missions, jobs or money yet
- Buildings cannot be entered and vehicles cannot be driven
- No sound
- You can walk through townspeople
