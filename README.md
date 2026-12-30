# Pac-Man with an ESP32 Controller

<img src="Pac_Man.png" alt="Pac-Man" width="120">

A browser-based Pac-Man game that you can play with the keyboard, by touch, or with a physical four-button controller built on an ESP32.

The game is written in plain HTML, CSS and JavaScript, with no dependencies and no build step. The controller runs a [MicroBlocks](https://microblocks.fun) program and talks to the game over Wi-Fi.

## Features

- Five levels, with larger mazes and one more ghost each time (from 1 to 5)
- Ghosts that wander, chase Pac-Man, or run away from him
- Three kinds of special items: power dots, snowflakes and cherries
- Three lives, with 3 seconds of invincibility after each hit
- Sound effects generated in the browser with the Web Audio API
- High score saved in the browser

## Quick start

The controller is optional. To play with the keyboard:

1. Clone or download this repository.
2. Open `index.html` in a browser.
3. Click **START GAME**.

Without a controller connected, the browser console shows repeated `ESP32 CONNECTION ERROR` messages. They don't affect the game.

## Controls

| Input | How to move |
| --- | --- |
| Keyboard | Arrow keys |
| Touch | Swipe on the game board, or use the on-screen arrows (shown on screens up to 768 px wide) |
| ESP32 controller | Four push buttons |

## How to play

Eat all the regular dots in the maze to finish the level. Your score and remaining lives carry over to the next level. Losing your last life sends you back to level 1.

| Item | Points | Appears | Effect |
| --- | --- | --- | --- |
| Dot | 1 | From the start | Clear them all to win the level |
| Cherry | 10 | Every 10 seconds | Bonus points only |
| Power dot | 30 | Every 30 seconds | 50/50 chance: the ghosts run away and can be eaten, or they all chase you |
| Snowflake | 40 | Every 20 seconds | Freezes the ghosts for 3 seconds |
| Fleeing ghost | 50 | After a power dot | Returns after 5 seconds |

Eating ghosts within 5 seconds of each other raises the reward: 50, then 100, then 150, and so on.

## Building the controller

### Parts

- ESP32 board
- 4 push buttons
- Breadboard and jumper wires
- Optional: an LED and a resistor

### Wiring

Connect each button between its GPIO pin and GND. The program turns on the internal pull-up resistors, so the buttons need no external ones.

| Part | GPIO |
| --- | --- |
| Up button | 17 |
| Right button | 5 |
| Down button | 18 |
| Left button | 19 |
| LED (optional, lights while Up is pressed) | 26 |

### Loading the program

1. Install [MicroBlocks](https://microblocks.fun) and connect the ESP32 over USB. If the computer doesn't detect the board, it may need a USB driver, such as the CP210x driver from Silicon Labs.
2. Install the MicroBlocks firmware on the board from the MicroBlocks menu.
3. Open `code.ubp`.
4. Change the hotspot name and password in the `wifi create hotspot` block. The defaults are `Network_Name` and `12345678`, and the password must have at least 8 characters.
5. Run the program.

### Connecting to the game

1. Connect your computer to the ESP32's Wi-Fi hotspot. You won't have internet access through it, and the game doesn't need any.
2. Open `index.html` and start playing.

To test the controller on its own, open `fatchCode.html` and hold down a button. The direction letter appears in the browser console.

## How it works

```mermaid
flowchart LR
    B[Push buttons] -->|GPIO| E[ESP32<br>hotspot + HTTP server]
    G[Game in the browser] -->|"GET http://192.168.4.1:8080/"| E
    E -->|"U / D / L / R"| G
```

The ESP32 creates a Wi-Fi hotspot and runs an HTTP server on port 8080. The game keeps sending it requests, waiting 50 ms after each one finishes. While a button is pressed, the ESP32 answers with one letter: `U`, `D`, `L` or `R`. The game uses it as Pac-Man's next direction.

The address is set in `getDirection()` in `pacman.js`. Change it there if your board uses a different one.

## Project structure

```text
├── index.html        Game page
├── pacman.js         Game logic, drawing, sound and input
├── pacman.css        Styles and animations
├── code.ubp          Controller program used with the game
├── code1.ubp         Variant that reads the buttons in a separate function
├── E2E_Test.ubp      Connection experiment, not compatible with the game
├── fatchCode.html    Controller test page
└── fatchCode.js      Controller test script
```

## Troubleshooting

- **The buttons do nothing:** check that the computer is still connected to the ESP32 hotspot. Some systems switch back to a network that has internet access.
- **The controller doesn't work from a hosted copy:** browsers usually block requests from an HTTPS page, such as GitHub Pages, to a local HTTP address. Open the game from your computer instead.
- **There is no sound:** click anywhere on the page. Browsers block audio until you interact with the page.

---

This is an unofficial fan project, not affiliated with or endorsed by Bandai Namco.
