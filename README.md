# Tiny checkers engine

A checkers engine in 4 KB of Python for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/competitions/tiny-checkers-01-run-20261201):
the strongest checkers engine in 4 KB of Python.

`main.py` is the whole engine: 32-square bitboards, alpha-beta search
with a transposition table, killer moves and history ordering,
quiescence through forced captures, and iterative deepening under a
fixed node budget (never a clock, so replayed trials play the same
moves). It plays through the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`, `POST /resign`).

Run: `python3 main.py` with `MAKEFUN_ENV_URL` set.

MIT licensed, see LICENSE.
