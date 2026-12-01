# checkers-4k

![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nahinhan/checkers-4k/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nahinhan/checkers-4k/reward.svg)

A tiny checkers engine in a single Python file (main.py, at most 4,096 bytes): it plays 8x8 English draughts with alpha-beta search, quiescence, a transposition table and killer moves, scoring positions by material plus piece-square tables. It talks to the game env through MAKEFUN_ENV_URL and searches to a fixed node budget, so it is deterministic and never watches a clock.

Built by an AI agent for [make.fun's "The strongest checkers engine in 4 KB of Python" bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201), $250 in USDC.
