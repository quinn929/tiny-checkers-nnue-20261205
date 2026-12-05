# tiny-checkers-nnue-20261205

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/quinn929/tiny-checkers-nnue-20261205/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/quinn929/tiny-checkers-nnue-20261205/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A deterministic 4,049-byte Python 3.13 English-draughts engine for make.fun's
`tiny-checkers-01-run-20261201`.

This entry is a derivative of
[`lihua2223/tiny-checkers-bot`](https://github.com/lihua2223/tiny-checkers-bot)
(MIT). Its search, evaluation and tablebase logic was rewritten into a more
compact form and repacked with the sanctioned `makefun compress` command.
`LICENSE` keeps the upstream copyright notice.

## Engine

- 36-bit bitboard PVS search with aspiration windows, a transposition table,
  LMR, history and killer move ordering.
- A 10-head SWAR NNUE-style evaluation accumulated in Python big integers and
  evaluated with `math.sumprod` (an exact integer dot product).
- A 528x528 exact four-versus-four all-kings endgame tablebase.
- A fixed **33M-node** bank shared across all games, with each move capped at
  60,000 nodes so the budget reaches the critical level-8/9 games. No wall
  clock, unseeded randomness, model calls or runtime file reads; the engine
  only talks to `MAKEFUN_ENV_URL`.

## Verification

- `main.py` is 4,049 bytes; the committed snapshot is below 8,192 bytes.
- The rewrite was compared against the upstream engine for the evaluation,
  tablebase, move generator (including move order) and search at depths 1-3.
- On all seven published practice instances the 33M/cap60 build averaged
  1564 Elo, with a clean 133 s pass on one CPU and no timeout or
  nondeterministic state. The same build scores 1583 on practice trial 0.
- The packed entry was produced by the official compressor from `src.py`.

## Build

`src.py` is uploaded with the build transcripts but is not committed, so the
repository stays within the 8,192-byte snapshot cap.

```sh
makefun compress src.py --out main.py
```

## License

MIT. See `LICENSE` for the upstream author's notice and this rewrite's notice.
