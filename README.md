# 🔭 Astronomy Steroid

**Magnification, exposure and moon maths for clear nights.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for stargazers and telescope owners who want the number now, not another account.

![Astronomy Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/astronomy-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Telescope magnification** (x)
- **Max useful magnification** (x)
- **Focal ratio** (f/)
- **Light gathering vs eye** (x)
- **Exposure 500 rule** (seconds)
- **Moon illumination approx** (%)
- **Star trail length** (pixels)
- **Angular size Moon** (arcminutes)
- **Planet opposition wait** (days)
- **Dew heater power** (W)
- **Dark sky drive value** (€/trip)
- **Image scale** (arcsec/pixel)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
