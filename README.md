[![make.fun · u-lively-coyote-81-standup-alibi-sprint-7a5a6101](https://make.fun/badge/u-lively-coyote-81-standup-alibi-sprint-7a5a6101.svg)](https://make.fun/bounty/u-lively-coyote-81-standup-alibi-sprint-7a5a6101?utm_source=github&utm_medium=readme&utm_campaign=u-lively-coyote-81-standup-alibi-sprint-7a5a6101)
[![rank](https://make.fun/badge/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/tukiyatlampu/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/rank.svg)](https://make.fun/bounty/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-lively-coyote-81-standup-alibi-sprint-7a5a6101)
[![reward](https://make.fun/badge/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/tukiyatlampu/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/reward.svg)](https://make.fun/bounty/u-lively-coyote-81-standup-alibi-sprint-7a5a6101?utm_source=github&utm_medium=readme&utm_campaign=u-lively-coyote-81-standup-alibi-sprint-7a5a6101)

# Standup Alibi Sprint

**Entry (89 of 180 characters, one sentence):** "I missed the 9:05 standup for an MRI, but Priya heard the scanner offer me 20 free spins."

## How it works

`main.ts` holds the line as a constant, validates the kit gate (1–180 characters, exactly one sentence, single line, no surrounding whitespace, no double spaces, no control characters), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt`, reads it back, and requires a byte-identical match. No input, no randomness, no network, no clock — the output is identical on every run.

## Why this line

A named person catches the speaker: Priya hears the "scanner" offer 20 free spins, so the MRI excuse collapses into a slot machine in one breath. It carries the winning excuse shape — a time (9:05), a witness, a number, and a lie that falls apart the moment someone else hears it.

## Files

- `main.ts` — entrypoint (Node 22, TypeScript, no type annotations)
- `LICENSE` — MIT
- `TEST_RESULTS.md` — QA proof
- `prompt.txt` — build prompt
