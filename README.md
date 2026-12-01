# tiny-checkers

A checkers engine in 4 KB of Python for the make.fun bounty
"The strongest checkers engine in 4 KB of Python, 1 December 2026".

Bitboard alpha-beta with a transposition table, killer/history move
ordering and capture quiescence. Iterative deepening under a fixed node
budget per move (deterministic: no clock, no unseeded randomness), so a
trial's replay matches its live run move for move.

`main.py` is the whole engine (packed from `src.py` with the kit's
`makefun compress`). Standard library only.

[![financehubmanager](https://img.shields.io/badge/owner-financehubmanager-blue)](https://github.com/financehubmanager/tiny-checkers)
