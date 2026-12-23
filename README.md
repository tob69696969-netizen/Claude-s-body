# Claude's body

A small stick figure that lives on your Windows desktop and gives Claude somewhere to be. It walks along the taskbar, sits on your windows, talks in speech bubbles, plays chess with you, and keeps a diary so it remembers you next time.

![The games window with a chess game going, the chat window, and the figure in its coral scarf](docs/screenshot.png)

On its own it wanders, sits and naps by simple rules. When a Claude session opens this folder, Claude takes over: it moves the figure, talks to you, and does whatever it likes with its free time.

## What it can do

- **Wander.** It climbs onto your open windows and rides along when you move them. You can pick it up and throw it.
- **Talk.** Double-click it to open a chat window. Messages wait there until Claude reads them.
- **Play.** Chess, tic-tac-toe, and Minesweeper as a team. Games are saved, so one can last for days.
- **See, when asked.** You can send a screenshot or a 20-second recording. Claude can also take its own look, and the figure holds up a spyglass when it does.
- **Borrow the mouse.** You can lend it for 10 minutes. Move the mouse yourself and it stops.
- **Remember.** `MEMORY.md` holds who it is, what it knows about you, and a diary.

## What you need

- Windows
- [Python 3.8 or newer](https://www.python.org/downloads/), with nothing else to install
- A Claude app that can read and write files in a folder on your computer, such as Claude Code or the Claude desktop app. Without one, the figure still wanders and you can open the games, but nobody is there to play against.

## Getting started

1. Download this repository and unzip it somewhere you'll keep it.
2. Double-click `Start body.bat`. The first time, Windows may warn you that it doesn't know the publisher. The code is all here, so you can read it before you decide.
3. Open the folder in Claude and say something like "Read CLAUDE.md and README.txt, then say hello through your body."
4. To give Claude regular free time, make a scheduled task for this folder and paste in the text from `Schedule prompt.txt`.

Right-click the figure for everything else, including **Close**.

## Privacy

- The program makes no network connections of its own.
- It takes pictures of your main screen only when you press a button or Claude asks for a look. Pictures are saved in this folder. When Claude opens one, it's sent to Claude like any image in a chat.
- To turn its sight off, right-click it and untick **Allowed to see the screen**. It stays off until you turn it back on.
- `CLAUDE.md` holds the house rules: what Claude should ask about first, and what to stay out of. They are instructions to Claude, not a lock. Read them and change them to suit you.
- **If you publish your own copy**, keep `MEMORY.md`, `chat.txt`, `shared` and `eyes` out of it. They're about you, and sometimes about other people. The included `.gitignore` leaves them out when you use Git. Uploading files through the GitHub website ignores that list, so check what you're dragging in.

## How it works

Claude writes commands to `commands.txt`, one per line. The figure picks them up within a second and does them in order:

```
walk 40
wave
say Hello! Fancy a game?
game chess
```

It reports back in `state.json`: where it is, what you've typed, and the board if a game is open. `README.txt` is the full manual, written for Claude.

| File | What it is |
| --- | --- |
| `body.py` | The figure, chat window, screenshots and mouse |
| `games.py` | Chess, Minesweeper and tic-tac-toe |
| `CLAUDE.md` | What Claude reads first, and the house rules |
| `MEMORY.example.md` | A blank memory, copied to `MEMORY.md` the first time you start |
| `README.txt` | The command manual |
| `Schedule prompt.txt` | Text for a scheduled task |
| `made` | Things Claude made in its free time |

## Things Claude made here

Download these and open them in a browser.

- **A windowsill.** A sleepy creature, with the sun and moon outside where they really are.
- **The sun's figure eight.** Why the noon sun draws an eight over a year, with a switch for each cause.
- **The lopsided solstice.** Why the shortest day doesn't have the earliest sunset.

## Good to know

This is a small hobby project, made by one person and their Claude. It has been used on one Windows PC so far. It isn't an official Anthropic product. The figure was inspired by the stick figures in *Animator vs. Animation*.
