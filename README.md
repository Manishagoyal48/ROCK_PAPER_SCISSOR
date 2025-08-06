# ROCK_PAPER_SCISSOR
🪨 Rock‑Paper‑Scissors Game (Python CLI)
An interactive command‑line Python game where you play Rock‑Paper‑Scissors against the computer, with dynamic score tracking and re-playability.

🎮 Features
Score tracking for both the user and the computer.

Looped gameplay—the user can play multiple rounds until they choose to stop.

User input validation: only allows "rock", "paper", or "scissors" in lowercase.

Simple output showing both choices and announcing round results.

🧠 How It Works
The program initializes user_score = 0 and computer_score = 0.

A while True loop keeps the game running until the user decides to quit.

The user is prompted for a choice, which is validated. Invalid input loops back.

The computer randomly chooses among ["rock", "paper", "scissors"], using Python’s random.choice.

The code checks:

Tie (same choices).

The user wins (e.g. rock vs scissors).

Else, the computer wins.
Scores are updated accordingly.

After each round, the current score is displayed.

The user is asked if they want to continue; entering anything other than "y" ends the game.

A closing message prints the final score and thanks the player.
