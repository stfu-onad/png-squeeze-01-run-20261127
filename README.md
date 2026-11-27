# PNG Squeeze — Lossless Screenshot Compressor

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/stfu-onad/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/stfu-onad/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127)

Lossless PNG compressor for 1280x720 RGBA screenshots. It decodes each
screenshot, picks the smallest exact representation — palette (by count or by
luminance), grey / grey+alpha, RGB or RGBA, with a tRNS key when one exact
fully-transparent value covers every non-opaque pixel — then chooses each
row's filter (fixed, minimum-sum, fewest-distinct-pairs, or brute force by
trial compression) and writes the winner with zlib level 9, trying several
level-9 variants (memLevel 8/9, default/filtered strategy) and keeping the
smallest. Fully deterministic: no clock, no randomness, no environment
dependence.

Practice score: **705,542** (house baseline fixed-paeth: 420,399), all 8
instances answered, ~10–30 s for the whole set on one CPU (limit 60 s).

## Run it

Node 22, stdlib only, nothing to install:

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `main.ts` — the whole compressor: PNG decoder, colour-type analysis,
  palette forms, per-row filter search, screening and final deflate
- `LICENSE` — MIT
