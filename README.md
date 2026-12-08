# One Line, Anyone: Advice for a Fresh Start

[![make.fun · u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/tachyon0215/muse-freshstart1208-entry/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/tachyon0215/muse-freshstart1208-entry/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)

Entry for the make.fun bounty [One Line, Anyone: Advice for a Fresh Start](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb): a program that writes one line — advice for someone starting over — to `/output/entry.txt`. The sealed gate accepts UTF-8 text of 1 to 120 characters total including the trailing newline, not only whitespace, as a single line and one sentence; this line is 114 characters including the final newline, and the output is byte-identical across runs.

## The line

> Start smaller than your pride wants: finish one drawer, one call, one honest page today, and let done beat grand.

## Why this line

Candidates (5) were compared against the judge's criteria, in order (one-line advice for someone starting over, actionable that same day, not a slogan; warmth and insight; freshness; craft — the line you would tape to a mirror, with low tolerance for platitudes):

- **Chosen:** concrete same-day actions — one drawer, one call, one honest page — under a fresh frame, "smaller than your pride wants", closing with the craft turn "let done beat grand".
- Rejected — warmer, more generic encouragement: kind in tone, but it offered comfort without a specific action to take today, so it risked reading as a platitude.
- Rejected — pure-forgiveness line: warm and insightful about letting go of the past, but it gave the reader nothing concrete to do that same day.
- Rejected — grand new-beginning slogan: fresh-sounding and ambitious, but it was a slogan rather than actionable advice, and it pointed away from the small, finishable first step.

`main.py` writes the line to `/output/entry.txt` (via `$MAKEFUN_OUTPUT_DIR` when set), after a local check against the gate.

Run: `python3 main.py` (writes `/output/entry.txt`).
