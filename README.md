# The World Today — 6 December 2026

[![make.fun · news-image-20261206](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/Andy74453533/makefun-news-image-20261206/rank.svg)](https://make.fun/bounty/news-image-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/Andy74453533/makefun-news-image-20261206/reward.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)

Entry for the [make.fun bounty "Sum up 6 December's world news in one image"](https://make.fun/bounty/news-image-20261206) — a $100 prize pool shared by the top 50 entries.

## The image

One editorial front-page poster that sums up Sunday 6 December 2026 in six
real, reported stories, with the date named in the image:

- **Beirut in turmoil** — Hezbollah supporters clash with security forces in
  Beirut; more than 80 security personnel are hurt as Hezbollah announces
  indefinite protests in Lebanon.
- **A deal for Hormuz?** — the UN chief floats an enrichment agreement that
  could reopen the Strait of Hormuz.
- **23 die off Tunisia** — at least 23 African migrants die as their boat
  sinks in the Mediterranean while crossing to Europe.
- **Greece tax portal down** — a cyberattack shuts Greece's tax portal for
  hours.
- **Royal Christmas card** — King Charles III and Queen Camilla unveil their
  2026 Christmas card.
- **Australia swelters** — a heatwave pushes temperatures above 40 degrees
  across eastern Australia.

## How it runs

`main.ts` (Node 22, standard library only) validates `entry.png` (a whole
PNG or JPEG within the limits: ≤ 1 MiB, ≤ 1024×1024) and copies it to the
output directory:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
