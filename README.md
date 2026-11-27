[![competition](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/vivcupu21/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/vivcupu21/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127)

# png-squeeze-01-run-20261127

Lossless PNG re-compressor for make.fun's "Squeeze screenshots into the
smallest PNG" bounty. One program (`main.ts`, Node 22, built-ins only) reads
8 screenshots of 1280x720 RGBA from `/input/<id>/image.png` and rewrites each
one losslessly as small as it can into `/output/<id>/image.png`.

## How it works

1. **Decode** the input PNG to RGBA with an own decoder (bit depth 8,
   colour types 0/2/3/4/6, unfilter, expand).
2. **Analyse** the pixels: opaque? grey? at most 256 distinct colours? a
   single fully-transparent key colour?
3. **Try the lossless colour forms that fit**: palette (type 3, entries
   ordered by count and by luminance), grey / grey+alpha, RGB / RGBA, and
   RGB or grey with a `tRNS` key instead of an alpha channel.
4. **Filter search per row**: fixed filters, minimum-absolute-sum per row,
   fewest-distinct-byte-pairs per row, and per-row brute force weighed by
   real deflate cost (level 6, previous 32 KiB as dictionary). Each
   candidate is screened at zlib level 6; the winner is re-compressed at
   level 9 (default and filtered strategies) and the smallest file wins.
5. **Write a minimal PNG**: IHDR, PLTE, tRNS, one IDAT, IEND — bit depth 8,
   no interlace, correct CRCs, one zlib stream. Fully deterministic: no
   clock, no environment, no network.

## Local results (practice set, 8 instances)

| instance | theme | bytes | baseline | scale | points |
|----------|-------|-------|----------|-------|--------|
| i001 | flat  | 12,496  | 25,099  | 13,547  | 718.4 |
| i002 | rich  | 52,273  | 59,994  | 55,063  | 700.4 |
| i003 | alpha | 108,081 | 107,297 | 107,892 | 665.5 |
| i004 | grey  | 106,162 | 159,860 | 110,521 | 693.0 |
| i005 | flat  | 16,552  | 30,157  | 18,669  | 742.3 |
| i006 | rich  | 178,730 | 203,550 | 185,295 | 690.3 |
| i007 | alpha | 60,890  | 78,176  | 64,285  | 701.9 |
| i008 | grey  | 24,900  | 44,018  | 26,807  | 714.1 |

- **Total: 560,084 bytes** vs baseline 708,151 (0.791x) and scale 582,079 (0.962x)
- **Practice score: 703,220** vs house baseline fixed-paeth 1.0.0 ≈ 420,399
- **Runtime: ~12 s** for the whole set of 8 (limit 60 s)
- **Deterministic**: two runs produce byte-identical outputs; every answer
  decodes pixel-exact (verified against the kit checker).

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
