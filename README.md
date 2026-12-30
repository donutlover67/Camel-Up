# Camel Up

A terminal version of the board game Camel Up, with a computer opponent that uses Monte Carlo simulation to choose its bets.

Built in Python from Jane Street AMP starter code. The pyramid and dice, the stacking-camel track, and the betting-ticket economy are my own.

## Features

- **Single player or local multiplayer:** play against the computer, or with two or more people at one keyboard.
- **Stacking camels:** a camel that moves carries every camel on top of it.
- **Betting tickets:** each color has tickets worth 5, 3, 2 and 2, taken in that order.
- **Monte Carlo opponent:** simulates the rest of the leg 10,000 times to estimate each camel's chance of finishing 1st or 2nd.
- **Advice mode:** shows a human player the same kind of odds and expected values the computer uses.

## Quick start

Requires Python 3 and a terminal that supports color and emoji.

```bash
git clone https://github.com/donutlover67/Camel-Up.git
cd Camel-Up
pip install -r requirements.txt
python CamelUp.py
```

## How to play

A game is one leg, which ends when all five dice have been rolled. Everyone starts with 3 coins. On your turn:

| Key | Action |
|---|---|
| `r` | Roll a die, move that camel 1 to 3 spaces, and earn 1 coin |
| `b` | Take the top betting ticket for a color |
| `a` | Show the odds and a suggestion (does not use your turn) |

When the leg ends, each ticket pays out:

| Your camel finished | Payout |
|---|---|
| 1st | The ticket's value |
| 2nd | +1 coin |
| 3rd or lower | -1 coin |

## How the opponent decides

For every simulated leg, the AI copies the board, rolls the remaining dice in random order, and records which camels finish 1st and 2nd. It then values the top ticket of each color:

```
EV = ticket_value * P(1st) + 1 * P(2nd) - 1 * P(3rd or lower)
```

Rolling always earns 1 coin, so the AI bets only when the best ticket's EV is above 1. Otherwise it rolls. The number of simulations is `TRIALS` in `AI.py`.

## Project structure

| File | Purpose |
|---|---|
| `CamelUp.py` | Entry point, game loop, prompts and payouts |
| `AI.py` | Monte Carlo simulation, expected values and advice |
| `Board.py` | Track, camel movement, tickets, rankings and rendering |
| `Pyramid.py` | Dice that have not been rolled yet |
| `Player.py` | Coins and bets |

## Limitations

The game covers a single leg. It does not include the full race, overall winner and loser bets, or desert tiles.
