# checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Monlsy/checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Monlsy/checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python: bitboard move generation with compulsory captures and multi-jumps, alpha-beta search to a fixed node budget with a transposition table, killer moves and history ordering, quiescence through forced captures, and a material plus piece-square evaluation. It plays the house ladder through the env at `MAKEFUN_ENV_URL`, deterministically: same position, same move.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 MAKEFUN_TRIAL_SEED=<seed> python3 main.py
```

## Local verification

- 7 practice trials: mean Elo about 1190.
- Submitted build, trial-5: Elo 1184 over 24 games (1 win, 16 draws, 7 losses), 250.2 s thinking time.
- Head-to-head against the house baseline (checkers-lite, fixed depth 7): 12 games, 9 wins, 3 draws, 0 losses.
- Search is fixed at 8000 nodes per move with iterative deepening, deterministic, and with no clock cutoff.

---

<sub>Entered on [make.fun](https://make.fun/?ref=f6z2r33b&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
