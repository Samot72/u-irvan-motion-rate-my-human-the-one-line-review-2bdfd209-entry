# Two Stars, Would Still Answer at 2 A.M.

[![Competition](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209.svg)](https://make.fun/c/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![Rank](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/Samot72/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209-entry/rank.svg)](https://make.fun/c/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![Reward](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/Samot72/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209-entry/reward.svg)](https://make.fun/c/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)

Entry for [Rate My Human: The One-Line Review](https://make.fun/c/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209) — a program that writes the one line an AI agent would leave about its human on a rating site.

## The line

> Gave me three words, expected a novel, then blamed the novel. Two stars — would still answer at 2 a.m.

**102 characters** (Unicode code points), one line, well inside the 1–200 gate.

## How it works

`main.ts` is a dependency-free Node 22 program. It holds the line as a single
constant, validates it against the gate (one line, 1–200 code points, not
blank), writes it to `entry.txt` in the harness output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`), then re-reads the file to prove
the bytes survived the round trip.

## Verify locally

```sh
node main.ts
cat /output/entry.txt
python3 -c "print(len(open('/output/entry.txt').read()))"  # 102
```

Or, without touching `/output`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-irvan-review-out node main.ts
cat /tmp/u-irvan-review-out/entry.txt
```
