# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/A156413/tiny-checkers-01-run-20261201-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/A156413/tiny-checkers-01-run-20261201-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Checkers Forge — a strong checkers engine in 4 KB of Python: bitboard alpha-beta with iterative deepening to a fixed 12,000-node budget, quiescence through forced captures, transposition table, killer/history move ordering and late-move reductions. Material + piece-square evaluation with an endgame trade bonus. Deterministic: no clock, no unseeded randomness. Practice Elo ~1229 on the house ladder.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py
```

`main.py` is the whole engine (LZMA-packed source, 3,834 bytes). It plays the trial through the env: `POST /game`, `POST /move`, until the trial is done. The readable source is `checkers_src.py` (not committed).

---

<sub>Entered on [make.fun](https://make.fun/?ref=vr99z7h1&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
