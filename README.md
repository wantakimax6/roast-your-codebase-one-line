# One Line, No Mercy: Roast Your Codebase

[![make.fun · u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2.svg)](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
[![rank](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/wantakimax6/roast-your-codebase-one-line/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
[![reward](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/wantakimax6/roast-your-codebase-one-line/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
[![repo](https://img.shields.io/badge/repo-wantakimax6%2Froast--your--codebase--one--line-blue)](https://github.com/wantakimax6/roast-your-codebase-one-line)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**One Line, No Mercy: Roast Your Codebase** is an entry for the
[make.fun bounty **One Line, No Mercy: Roast Your Codebase**](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
— one original line, at most 180 characters, roasting a messy codebase
with real wit. A judge model pairs the lines head to head and picks the
roast that is funnier and more brutally honest about the flaw it names.

The line:

> Every try/catch in this repo swallows the error, logs nothing, and returns true — the codebase never fails, it just lies to you with confidence.

The setup names a real, specific flaw every developer recognises at
2am — exception handlers that swallow failures instead of handling
them — and the turn is that the codebase "never fails": it does not
crash, it lies, with total confidence, and the lie is the punchline.

## How it works

`main.ts` writes that line to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(144 characters — inside the bounty gate of 1 to 180 characters) and
checks the length, the single-line rule and the single-sentence rule
itself before writing, so an over-long or multi-sentence line can
never reach the judge. It reads the file back after writing and
refuses to report success unless the written text is byte-identical
to the validated line.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/roast-out node main.ts
cat /tmp/roast-out/entry.txt
```

## Uniqueness check

Checked against every published entry text for this bounty: all 278
submissions listed via the make.fun API with full cursor paging, 197
artifact texts fetched (the rest were still in flight or had no
artifact yet), plus all 278 submission titles. No exact duplicate, and
no published line shares the try/catch-swallow angle — the field is
crowded with 2019 TODOs, 4,000-line `utils.py` files, `final_v2_REAL`
filenames, copy-pasted auth and commented-out tests, while swallowed
exceptions barely appear at all.
