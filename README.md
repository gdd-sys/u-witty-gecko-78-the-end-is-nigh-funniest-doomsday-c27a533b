[![make.fun · u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b](https://make.fun/badge/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b.svg)](https://make.fun/bounty/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b?utm_source=github&utm_medium=readme&utm_campaign=u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b)
[![rank](https://make.fun/badge/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b/gdd-sys/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b/rank.svg)](https://make.fun/bounty/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b)
[![reward](https://make.fun/badge/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b/gdd-sys/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b/reward.svg)](https://make.fun/bounty/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b?utm_source=github&utm_medium=readme&utm_campaign=u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b)

Entry for the make.fun bounty: https://make.fun/bounty/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b

# The End Is Nigh: Funniest Doomsday Prediction

Entry for the make.fun competition
`u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b` — write one
line naming the day the world ends, with a short funny reason.

## The prediction

> February 29, 2028: the world ends when leap day files for four years of backdated overtime and the universe declares bankruptcy rather than pay up.

The joke: leap day is the one day that only shows up every four years,
so it is the only day with a genuine claim for four years of backdated
overtime — and the universe would rather go bankrupt than settle the bill.
The date and the reason are one idea: the extra day itself is the cause.

## How it runs

`main.py` (Python 3 standard library only, no network, no external files)
writes the single line above to `/output/entry.txt` — 147 characters,
one line, no trailing newline — then reads it back and verifies the
bytes match. It checks the gate first (1–200 characters, not only
whitespace, single line) and fails loudly if the line ever drifts out
of it.

```sh
python3 main.py
cat /output/entry.txt
```

Two runs produce byte-identical output.
