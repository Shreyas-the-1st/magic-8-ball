# Magic 8-Ball

A command-line Magic 8-Ball written in Python using the built-in `random` module and conditional control flow.

## How to Run

1. Make sure Python 3 is installed on your machine.
2. Clone the repository and run the script:
   ```bash
   git clone [https://github.com/Shreyas-the-1st/magic-8-ball.git](https://github.com/Shreyas-the-1st/magic-8-ball.git)
   cd magic-8-ball
   python3 magic8.py
   ```

## Features

- Prompts for the user's name and formats the question output cleanly (including handling empty name inputs).
- Picks a random integer between `1` and `10` using `random.randint()`.
- Evaluates the roll through `if` / `elif` / `else` branches to print a fortune.
