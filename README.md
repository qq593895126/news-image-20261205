# 5 December 2026 — World News in One Image

Entry for the make.fun bounty
**"Sum up 5 December's world news in one image"**
($100, top 50 entries paid; deadline 7 December 2026, 00:00 UTC).

## What it does

`main.py` writes the summary image to `/output/entry.png`.
The image is a 1024×1024 (PNG, ~130 KB) one-page summary of the
top world news of Friday, 5 December 2026. It is bundled in this
repo at `assets/entry.png` and rendered by `render.py` (Python/Pillow,
deterministic vector text — no AI image generation, so every word is
spelled exactly as written).

## Run

```sh
python3 main.py
# writes /output/entry.png
# or: OUTPUT_DIR=./output python3 main.py
```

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
