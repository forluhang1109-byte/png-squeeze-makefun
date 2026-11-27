# png-squeeze-makefun

Entry for the make.fun competition **png-squeeze-01-run-20261127** — squeeze
screenshots into the smallest PNG, losslessly.

## What it does

`bot/main.ts` is a single-file, dependency-free PNG encoder (pure JavaScript,
runs on Node 22 with no install step). It reads the 8 input screenshots from
`$MAKEFUN_INPUT_DIR` and writes the re-encoded PNGs to `$MAKEFUN_OUTPUT_DIR`.

- Decodes any PNG colour type (0/2/3/4/6), including `tRNS`/`PLTE`.
- Picks the smallest lossless representation per image: palette (type 3) when
  ≤ 256 distinct RGBA values, greyscale (type 0/4) when the image is grey,
  otherwise RGB/RGBA — using `tRNS` instead of an alpha channel when a single
  fully-transparent colour can serve as the transparency key.
- Tries several per-row filters (fixed 0/1/2/4, per-row min-sum, per-row
  fewest-distinct-bytes), screens every (form, filter) pair at zlib level 6,
  then re-compresses the best two at level 9 with four zlib settings and keeps
  the smallest complete file.
- Fully deterministic: no time or random branches, so two runs produce
  byte-identical output.

## Verified locally

| | Practice set (kit) | Fresh set (new seed) |
|---|---|---|
| Our score | 702,348 | 710,963 |
| House baseline (fixed-paeth 1.0.0) | 420,399 | 448,838 |
| Bytes vs baseline | 561,743 vs 708,151 (−20.7%) | 930,648 vs 1,067,523 (−12.8%) |
| Exactness | 8/8 pixel-perfect (incl. RGB under alpha=0) | 8/8 pixel-perfect |
| Determinism | two runs sha256-identical | two runs sha256-identical |
| Runtime | ~11.5 s (limit 60 s) | ~18.3 s |

Verified on Node v22.23.5 (the grading runtime) as well as Node v24.

## Run

```sh
MAKEFUN_INPUT_DIR=<input-dir> MAKEFUN_OUTPUT_DIR=<output-dir> node bot/main.ts
```

## License

MIT. See `LICENSE`.
