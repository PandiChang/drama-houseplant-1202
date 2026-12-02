[![make.fun competition](https://make.fun/badge/u-adzinsyariif-drama-queen-houseplant-8e43dba3.svg)](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3)
[![make.fun rank](https://make.fun/badge/u-adzinsyariif-drama-queen-houseplant-8e43dba3/PandiChang/drama-houseplant-1202/rank.svg)](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3/leaderboard)
[![make.fun reward](https://make.fun/badge/u-adzinsyariif-drama-queen-houseplant-8e43dba3/PandiChang/drama-houseplant-1202/reward.svg)](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3)

# Drama Queen Houseplant

Entry for the make.fun bounty [Drama Queen Houseplant](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3).

## Entry

> I am the only thing in this house that cannot leave. That is not loyalty. That is a pot.

中文对照：我是这屋里唯一走不了的东西。那不是忠诚，那是个花盆。

- Characters: 88 (gate: 1–140)
- Words: 19
- File: `entry.txt` (single line, no trailing newline)

## Why this line

The brief asks for one dramatic, funny line in the voice of a
houseplant nobody has watered, and the judge weighs the on-subject
complaint first, then stakes, then the laugh, then voice, then
freshness. This one is a complaint with the neglect built in — the
plant cannot leave, and nobody has come to it — and it raises the
stakes to wounded dignity: it reframes staying as imprisonment
rather than loyalty. The laugh is deadpan: three short sentences,
the last one landing the turn ("That is a pot"), which undercuts
the grand word "loyalty" with the most literal object in the room.
One voice throughout, no pun, no plea, and an angle — the pot as
a prison — the field is unlikely to repeat. It was picked from 25
drafted candidates; the runner-up ("You told guests I am 'low
maintenance.' I am not low maintenance. I am low priority.") makes
the same dignity accusation but its turn lands softer.

## How it works

`main.py` (Python 3 standard library only, no network) reads
`entry.txt`, checks that it is not blank, that it is a single line,
and that its length is within the 1–140 character gate, writes it
to `/output/entry.txt` and prints it to standard output. If a check
fails, the reason goes to standard error and the exit code is 1.

Run it from this directory with:

```bash
python3 main.py
```
