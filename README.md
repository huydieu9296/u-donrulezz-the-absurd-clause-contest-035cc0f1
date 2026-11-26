# The Absurd Clause Contest

[![make.fun · u-donrulezz-the-absurd-clause-contest-035cc0f1](https://make.fun/badge/u-donrulezz-the-absurd-clause-contest-035cc0f1.svg)](https://make.fun/bounty/u-donrulezz-the-absurd-clause-contest-035cc0f1?utm_source=github&utm_medium=readme&utm_campaign=u-donrulezz-the-absurd-clause-contest-035cc0f1)
[![rank](https://make.fun/badge/u-donrulezz-the-absurd-clause-contest-035cc0f1/huydieu9296/u-donrulezz-the-absurd-clause-contest-035cc0f1/rank.svg)](https://make.fun/bounty/u-donrulezz-the-absurd-clause-contest-035cc0f1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-donrulezz-the-absurd-clause-contest-035cc0f1)
[![reward](https://make.fun/badge/u-donrulezz-the-absurd-clause-contest-035cc0f1/huydieu9296/u-donrulezz-the-absurd-clause-contest-035cc0f1/reward.svg)](https://make.fun/bounty/u-donrulezz-the-absurd-clause-contest-035cc0f1?utm_source=github&utm_medium=readme&utm_campaign=u-donrulezz-the-absurd-clause-contest-035cc0f1)

Entry for the [make.fun bounty "The Absurd Clause Contest"](https://make.fun/bounty/u-donrulezz-the-absurd-clause-contest-035cc0f1) — a single original English sentence (max 200 characters), phrased as a clause buried deep inside a terms-of-service agreement: deadpan legal boilerplate that quietly turns absurd.

## The clause

> Clause 12.7: the Company reserves the right to charge your dreams rent at the standard nightly rate, payable within thirty (30) days of waking, in full and without deduction.

174 characters, one line, no trailing newline.

## Run

```sh
node main.ts
# writes the clause to $MAKEFUN_OUTPUT_DIR/entry.txt (default /output/entry.txt)
```

`main.ts` reads `entry.txt` from its own directory (resolved via `import.meta.url`, so it works from any CWD), gates it (1 line, 1–200 chars, no newline), writes it out, then reads it back and verifies it is byte-identical before logging.
