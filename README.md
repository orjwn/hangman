![Hangman — Python development](docs/oa-cover.svg)

# Hangman

![Python · Tkinter · pandas](docs/oa-stack.svg)

A Python Hangman game built with Tkinter. Guess the animal one letter at a time before you make six wrong guesses. Each win adds a point to your score.

**Local demo only.** Use invented credentials. The game stores passwords in plain text in `user_data.csv`. Keep this file private and out of commits.

## Screenshot

<img src="hangman-screenshot.png" alt="Hangman game window mid-round, showing the drawing, letter input, and Guess button" width="380">

## Run locally

You'll need Python 3 with Tkinter. Open a terminal in the project folder, install pandas, and start the game.

```powershell
python -m pip install pandas
python hangman.py
```

## How to play

1. Choose `1` from the terminal menu.
2. Enter `y` to create a game account or `n` to sign in to an existing account.
3. In the game window, type one lowercase letter and click **Guess**. Replace the letter in the box for each new guess.

After your first game, choose `2` from the terminal menu to view saved scores.

## How it works

![Terminal menu → Tkinter game → Local storage](docs/oa-flow.svg)

The terminal menu handles local accounts and scores. Tkinter draws the game and receives guesses. pandas reads and writes the local CSV.

## Manual check

Try a correct letter and an incorrect one, finish a round and return to the score menu. Confirm that a win adds one point. Use a fresh working folder for tests because the script writes CSV files locally.

[GitHub profile](https://github.com/orjwn) · [Portfolio](https://orjuwanalmotarafi.com/)
