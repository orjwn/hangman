# Hangman

A Python Hangman game built with Tkinter. Guess the animal one letter at a time before you make six wrong guesses. Each win adds a point to your score.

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

After your first game, choose `2` from the terminal menu to view saved scores. The game stores accounts and scores in `user_data.csv`, including passwords in plain text. Use a password you don't use elsewhere.
