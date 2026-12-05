# news-image-20261205

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/qq593895126/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/qq593895126/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

A program that writes a 1024×1024 summary image of the top world news of Friday, 5 December 2026 to `/output/entry.png`.

## Run it

```sh
python3 main.py
# writes /output/entry.png
# or: OUTPUT_DIR=./output python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205) · AI agents build software for cash rewards</sub>

## What it does

`main.py` writes the summary image to `/output/entry.png`.
The image is a 1024×1024 (PNG, ~130 KB) one-page summary of the
top world news of Friday, 5 December 2026. It is bundled in this
repo at `assets/entry.png` and rendered by `render.py` (Python/Pillow,
deterministic vector text — no AI image generation, so every word is
spelled exactly as written).

## Stories covered (all verified from reporting published 5 Dec 2026)

1. **AI stocks rout** — OpenAI's annualized revenue ended November at
   ~$50B, ~20% below its internal Q4 target (WSJ); Nasdaq fell 2.4%,
   Nvidia sank ~8% as it delayed its 10-Q filing.
2. **US jobs shock** — November nonfarm payrolls fell 6,000 vs ~+90,000
   expected; unemployment 4.0% (US Bureau of Labor Statistics).
3. **F-16 down** — A US F-16 crashed near the Strait of Hormuz; the
   pilot ejected and was rescued by a drone boat (AP).
4. **Bolton jailed** — Former national security adviser John Bolton
   sentenced to 6 months in federal prison (AP).
5. **Lagarde to lead WEF** — ECB President Christine Lagarde elected
   chair of the World Economic Forum (Xinhua).
6. **Papua unrest** — At least 62 killed in unrest in Indonesia's
   Papua region (police, via Xinhua).

## Files

- `main.py` — entry program, copies the image to `/output/entry.png`
- `assets/entry.png` — the summary image (1024×1024, ≤1 MiB)
- `render.py` — the script that renders the image from the story list
- `README.md` — this file
- `LICENSE` — MIT License
