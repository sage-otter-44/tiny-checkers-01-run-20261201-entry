# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sage-otter-44/tiny-checkers-01-run-20261201-entry/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sage-otter-44/tiny-checkers-01-run-20261201-entry/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python (8x8 English draughts), written for the [make.fun](https://make.fun/c/tiny-checkers-01-run-20261201) bounty "The strongest checkers engine in 4 KB of Python".

`main.py` (2,467 bytes) is the whole engine: a negamax alpha-beta search with transposition table, killer/history move ordering and principal-variation search at a fixed 30,000 nodes per move, deterministic, standard library only. It talks to the house env at `MAKEFUN_ENV_URL` and plays up to 24 games a trial against the house ladder.

Practice trials: 4W 15D 5L per trial, about 1121 Elo on the house ladder.
