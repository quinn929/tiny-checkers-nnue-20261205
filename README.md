# tiny-checkers-nnue-20261205

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/quinn929/tiny-checkers-nnue-20261205/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/quinn929/tiny-checkers-nnue-20261205/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A deterministic 4 KB Python 3.13 English-draughts engine for make.fun's
`tiny-checkers-01-run-20261201`.

This entry is a derivative of the public MIT-licensed 4 KB engines
[`histurelinker/tiny-checkers-4k`](https://github.com/histurelinker/tiny-checkers-4k)
and [`xyjk0511/tiny-checkers-01-20261201`](https://github.com/xyjk0511/tiny-checkers-01-20261201).
The original engines are 36-bit bitboard PVS checkers engines with quantized
SWAR NNUE evaluation; the copyright notices are kept in `LICENSE`.

## Changes in this entry

- Lowered the deterministic node bank to **60M** after the 100M build hit the
  official 360-second thinking clock (403s wall, 17 of 24 games forfeited).
  The 60M build finished a 24-game official practice trial in 128s here.
- Tuned the search to the smaller budget: king value 80, depth cap 26, and
  capture-count move ordering at interior nodes; the transposition table stays
  at 128k entries and the two-man handicap budget uses the full list.
- Re-packed the source with the sanctioned `makefun compress` so the packed
  `main.py` is byte-for-byte the source in `src.py`.
- Kept every move deterministic: fixed node budgets, no wall clock, no
  unseeded randomness, and no model calls.

## Verification

- `main.py` is under 4,096 bytes; the repository snapshot is under 8,192 bytes.
- The 60M build scored 1533 Elo (3W/16D/5L) in a 24-game practice trial, with
  the live and replay states byte-identical. Local matches and
  `makefun grade-local` are recorded in the session transcripts uploaded with
  the submission.
- No file besides `main.py` is read at runtime; the engine only talks to
  `MAKEFUN_ENV_URL`.

## Build

```sh
node cli/makefun.mjs compress src.py --out main.py
```

## License

MIT. See `LICENSE` for the original authors' notices and this fork's notice.
