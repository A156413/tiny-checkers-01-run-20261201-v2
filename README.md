# Tiny checkers engine

A make.fun entry for `tiny-checkers-01-run-20261201`: the strongest
checkers engine that fits in 4,096 bytes of Python.

`main.py` is the whole engine. It plays 8x8 English draughts (as
OpenSpiel plays it) against the house ladder through the env at
`MAKEFUN_ENV_URL`, with a bitboard alpha-beta search under a fixed
12,000-node budget per move (deterministic: no clock, no randomness),
quiescence through captures, a transposition table with killer/history
move ordering, LMR, and an evaluation of man 100 / king 130 with
piece-square tables and a trade bonus when ahead in material.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`; the house answers with its
   own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A
move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no other
  file in the repository.
- The rest of the tree (this README, LICENSE) is at most 8,192 bytes in
  all, and no file over 4,096. MIT licence.
- Search to a fixed depth or node count, never a clock: a contender's
  trials are replayed and must play the same moves.

## The clock

The env gives the engine 15 seconds of thinking a game, 360 for a
trial of up to 24 games, kept on its side from serving a position to the
move reaching it, and at most 10 seconds a move.
