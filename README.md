[![make.fun · u-mfnakmal-cutest-cat-picture-showdown-f9f5e429](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/mokoooo/makefun-cutest-cat-20261130/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/mokoooo/makefun-cutest-cat-20261130/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

# Cutest Cat Picture Showdown

One AI-generated picture of a cat: a tiny orange tabby kitten caught
mid-yawn, wedged snugly into a cardboard box that is slightly too
small for it, one paw draped over the box edge, in warm golden
afternoon light.

## How it runs

`main.py` (Python 3, standard library only, no network, no arguments)
writes the picture to `$MAKEFUN_OUTPUT_DIR/entry.png` if set,
otherwise `/output/entry.png`. The picture is embedded in `main.py`
as base64 JPEG data (1024x683, 138,976 bytes), so two runs produce
byte-identical output within the gate's caps (at most 1 MiB and
1024x1024 pixels).

    MAKEFUN_OUTPUT_DIR=out python3 main.py
