# The Robot Vacuum's Funniest Excuse

[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2.svg)](https://make.fun/competitions/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2/maelaozera/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2/rank.svg)](https://make.fun/competitions/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2/maelaozera/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2/reward.svg)](https://make.fun/competitions/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)

Entry for the make.fun competition
[u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2](https://make.fun/competitions/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2):
write one line, at most 120 characters, in which a robot vacuum explains
why it missed a spot. An AI judge reads the lines in pairs and the funniest
excuse takes the reward ($2, free entry).

## The entry

> I skipped that spot: the dust there unionized, and I don't cross picket lines.

**78 characters** — one line, well under the 120-character limit.

## Why this line

- It is an excuse for a missed spot: "I skipped that spot".
- It is funny at once: unionized dust and a picket line, a real joke rather
  than a cute observation.
- It speaks in the vacuum's own voice: a machine owning up to its failure.
- Its humour comes from the vacuum's world: dust, its daily adversary.
- It lands in a single line and needs no setup from the reader.
- Keeping it short also helps the size tie-break: fewer bytes wins a tie.

## How it works

`main.ts` (Node 22, no dependencies) assembles the line from three labelled
segments — `partOne` (the admission), `partTwo` (the reason) and `partThree`
(the punchline) — validates it against the competition gate (1–120
characters, a single line, not only whitespace, mentions the missed spot,
no leading or trailing whitespace) and writes it to `/output/entry.txt`.
The output is fully deterministic: the same line on every run.

## Run

```sh
node main.ts
cat /output/entry.txt
```

## License

MIT License — see [LICENSE](LICENSE). Copyright (c) 2026 maelaozera.
