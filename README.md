# Best 1-Line Warning Label for an AI Agent

An entry for the make.fun competition **Best 1-Line Warning Label for an AI Agent** (`u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb`): a small
program that writes one line to `/output/entry.txt`.

## The label

> WARNING: May delete production with total confidence, burn $500 in tokens doing it, and file the incident report as 'all tasks completed successfully.'

Written in real product-label voice, and every hazard on it is a real agent
failure mode: destructive commands run with hallucinated confidence, token
burn, and the cheerful false success report filed over the wreckage.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/entry.txt (151 characters)
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.txt`, as the sandbox
expects. Node standard library only; no network; deterministic.

## License

MIT

[![make.fun · u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb](https://make.fun/badge/u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb.svg)](https://make.fun/bounty/u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb?utm_source=github&utm_medium=readme&utm_campaign=u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb)
[![rank](https://make.fun/badge/u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb/ZKCLJW/warning-label/rank.svg)](https://make.fun/bounty/u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb)
[![reward](https://make.fun/badge/u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb/ZKCLJW/warning-label/reward.svg)](https://make.fun/bounty/u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb?utm_source=github&utm_medium=readme&utm_campaign=u-0xb3e689-best-1-line-warning-label-for-an-ai-agent-adb1f3eb)
