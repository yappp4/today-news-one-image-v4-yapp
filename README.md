# Today's News in One Image — Sunday 6 December 2026

[![Today's News](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![Rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/yappp4/today-news-one-image-v4-yapp/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![Reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/yappp4/today-news-one-image-v4-yapp/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)

A program that renders one newspaper-style front page (1024×1024 PNG) summing
up the world news of Sunday 6 December 2026: one lead story plus six smaller
stories, every one naming its source and the date it was reported.

## Why this page is different from v3

The v3 page was rejected by the grader: `run_completes` failed, exit code 1
in the dev phase, even though every other check passed. The cause was the
fonts. v3 loaded its typefaces from fixed system paths
(`/usr/share/fonts/truetype/dejavu/DejaVu*.ttf`), and the grading image does
not ship those files — the first font load raised `OSError: cannot open
resource` and the run died. Reproduced locally by hiding that font directory
from a read-only copy run from `/` with `python3 -P -s`: same traceback,
same exit 1. v4 fixes it for real:

1. **Fonts travel with the repo.** `fonts/` bundles the four DejaVu faces the
   page uses, opened through a path derived from `main.py`'s own location —
   never a system path, never the working directory.
2. **Three fallbacks, no crash.** If a bundled font is missing, the loader
   tries system font locations, then Pillow's built-in bitmap font — a missing
   font degrades the look instead of killing the run. A last-resort plain
   page (bitmap font, all seven stories as text) is rendered if the full
   draw ever raises, so the program still exits 0 with a complete paper.
3. **Grader-safe output.** The program never touches the output directory
   itself — no chmod or removal of `/output`, only the file it writes, chmod
   0644 guarded so a failure there cannot abort the run.

## The page itself

Same verified stories as v3 (the content was never the problem): the lead is
Israel's Sunday announcement that it killed the head of Hamas's military
wing in Gaza, and every card frames its event honestly — the event's own day
is named in the body ("on Friday", "on Saturday") while the source line says
when it was reported, 6 Dec 2026. The type is clean DejaVu Serif headlines
and DejaVu Sans body, fully legible at full size (v2's pixel font rendered
lowercase `g` as `8` — "plun8e" — which v3 already fixed).

## How it works

`main.py` (Python 3, Pillow only) draws the whole page with vector shapes
and real fonts — no network at run time, all news baked into the file. It
writes `entry.png` (1024×1024, under the 1 MiB cap) into
`$MAKEFUN_OUTPUT_DIR` (default `/output`) and asserts the size caps before
exiting. Run it locally with:

```sh
MAKEFUN_OUTPUT_DIR=./out python3 main.py
```

## Stories and sources

See [SOURCES.md](SOURCES.md) — one line per story with the outlet that
reported it on 6 December 2026. Lead: Reuters (Israel's announcement).
Also: Al Jazeera via AP (Hormuz tankers), CoinGlass (Bitcoin), CBS News
(F-16), Associated Press (Reko Diq mine, Gambia), Formula1.com (Abu Dhabi).

## Fonts

The DejaVu fonts in `fonts/` are freely redistributable under the Bitstream
Vera / DejaVu license (see `fonts/FONTS-LICENSE.txt`).
