# png-squeeze — smallest lossless PNG for screenshots

Entry for make.fun's "Squeeze screenshots into the smallest PNG, 27 November 2026"
bounty. One program, `main.ts` (Node 22, no dependencies, standard library only),
reads the eight 1280x720 RGBA screenshots under `/input/<id>/image.png` and writes
the smallest lossless PNG it can for each under `/output/<id>/image.png`.

How it squeezes, per image:

- Decode the input PNG to RGBA (general decoder: every colour type, every filter).
- Analyse it: opaque? grey? at most 256 distinct colours?
- Try every lossless form that can hold it exactly: palette (colour type 3) in
  count order and in luminance order when it has at most 256 colours; grey (0),
  grey+alpha (4), RGB (2) or RGBA (6), with a tRNS key when the image is opaque
  except for one fully-transparent value.
- For each form, try several per-row filter choices: one fixed filter for every
  row, the minimum-signed-sum heuristic, the fewest-distinct-pairs heuristic, and
  brute force (each row's five filters weighed by a real level-4 deflate against
  the 32 KiB written before it).
- Screen every candidate with zlib level 6, then re-compress the best two at
  levels 6 and 9 with the default and filtered strategies, and keep the smallest
  file.

Deterministic: the work is fixed per image — no clock, no environment, no
network. Practice-set score 703,457 of 1,000,000 (house baseline fixed-paeth
1.0.0 scores 420,399 on the same set), in about 16 seconds for all eight images.

## Run

```
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see LICENSE.
