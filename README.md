# Snakes and Ladders 3D

**[Play now in your browser](https://arvindsinha1218.github.io/Snakes-and-ladders-3D/)**

![The game in play: a fox, frog, rabbit and penguin on a stepped, colourful board with snakes and ladders, on a palm-tree island](screenshot.png)

A 3D animated snakes and ladders game that runs in the browser. Animal pieces hop up a stepped board on a tropical island, climb ladders hand over hand, and get swallowed by snakes that strike when you land on them.

One to four players, each a person or the computer, sharing one screen.

## Run it yourself

Download or clone the repo and open `index.html` in a modern browser. There is nothing to install or build.

```
git clone https://github.com/arvindsinha1218/Snakes-and-ladders-3D.git
```

You need an internet connection, because the 3D library and fonts load from the web, and a browser with WebGL (3D graphics) turned on.

## How to play

The first player to reach square 100 wins.

1. The game opens with you as the Fox against a computer Frog. To change this, open **Players and rules** (the people button, top right), set each animal to **Person**, **Computer** or **Not playing**, and choose **Start new game**.
2. On your turn, roll the die. Your piece moves that many squares.
3. Play passes to the next player. Computer players roll by themselves.

### Rules

- **Ladders:** land at the foot of a ladder and you climb to the top.
- **Snakes:** land on a snake's head and it swallows you down to its tail.
- **Rolling a six:** you roll again. A third six in a row ends your turn without moving.
- **Finishing:** you need the exact number to reach 100. If you roll too high, you stay where you are.
- **Sharing a square:** pieces can share a square. Nobody gets sent back.

### Where they go

| Ladder from | Up to | | Snake from | Down to |
|---:|---:|---|---:|---:|
| 4 | 25 | | 17 | 7 |
| 9 | 31 | | 46 | 15 |
| 21 | 42 | | 63 | 23 |
| 28 | 53 | | 67 | 34 |
| 36 | 57 | | 87 | 55 |
| 51 | 72 | | 93 | 73 |
| 62 | 81 | | 95 | 76 |
| 71 | 91 | | 98 | 78 |

## Controls

| Action | How |
|---|---|
| Roll the die | **Roll the die** button, Space, Enter, or click the die |
| Turn the board | Drag |
| Zoom | Scroll, or pinch on a touch screen |
| Reset the view | Double-click the board |
| Follow camera on or off | Camera button, top right |
| Full screen | Corner-arrows button, top right, or F. Not available on iPhone |
| Sound on or off | Speaker button, top right |
| Speed up the animation | **Faster moves**, in **Players and rules** |

Your game is saved in your browser after each turn, so you can close the page and carry on later. If your device is set to reduce motion, most of the animation is turned off.

## How it's made

Everything is in `index.html`: plain HTML, CSS and JavaScript, with [three.js](https://threejs.org) r128 for the 3D. The models, textures and sounds are all generated in code, so the game needs no asset files.

To move a ladder or snake, edit the `LADDERS` and `SNAKES` lists near the top of the script. Each entry is `from: to`. The board, models and rules all follow those lists. The snake colours are set for up to eight snakes, so add a pair to `SKIN` for each extra one.

## License

Released under the [MIT License](LICENSE).
