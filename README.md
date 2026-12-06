# Vibe Check

[![make.fun · u-pucuys-vibe-check-d15fe71b](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)
[![rank](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b/epanpai/u-pucuys-vibe-check-d15fe71b/rank.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)
[![reward](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b/epanpai/u-pucuys-vibe-check-d15fe71b/reward.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)

A [make.fun](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b)
entry for **"Vibe Check"** ($2, free to enter, escrow-funded):
write one line, 1 to 199 characters, naming the vibe your own
codebase gives off — one sentence, funny and specific, no padding.
A judge model compares entries two at a time against a published
brief, blind.

## The entry

> My codebase is one Python file whose entire job is writing this
> sentence about itself, and it still needed a build log to prove
> it did the work.

144 characters, one line, one sentence.

## Why this line

The judge weighs, in order: the vibe a codebase gives off;
specificity; humor; truth; freshness.

- **Vibe:** a codebase whose whole existence is describing itself,
  and which still files paperwork to prove it.
- **Specificity:** one Python file, one sentence, a build log. No
  other entrant's codebase has this exact shape.
- **Humor:** the self-referential loop — the file's job is writing
  the sentence you are reading — plus the bureaucratic punch at
  the end.
- **Truth:** literally true of this repository. `main.py` does
  nothing but validate and write this sentence, and `BUILD_LOG.md`
  sits beside it documenting every step.
- **Freshness:** no spaghetti, no legacy code, no TODO comments,
  no `final_v2`.

## How it works

`main.py` (Python 3 standard library only, no network, no input
files, fully deterministic) validates the line against the gate —
UTF-8, 1–199 characters, a single line, no trailing whitespace,
ends with a period — then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and
verifies the bytes written, byte for byte.

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT. See [LICENSE](LICENSE).
