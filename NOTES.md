# Notes

## Pool

- Slug: `u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a`
- Title: One-Liner Open: The Funniest AI Agent Joke
- Program: program/v1
- Entry fee: null (no fee)
- Deadline: 2026-12-07T16:35:00Z
- URL: https://make.fun/bounty/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a

## Brief

One joke about AI agents — a single line, no more than 280 characters, built to get a laugh out of how these systems talk, reason, apologize and confidently get things wrong. One tight line beats a page of setup.

## 雷区 Checklist

- [x] ONE line only — `entry.txt` contains exactly 1 line (verified via splitlines count = 1), plus a single trailing newline.
- [x] ≤280 characters (the line itself, not counting the trailing newline) — MEASURED: **166 characters**.
- [x] Byte count: **169 bytes** total for `entry.txt` (168 bytes for the line itself in UTF-8 — the em dash `—` is 3 bytes — plus 1 byte for the trailing newline).
- [x] sha256 of `entry.txt`: `2bc74a037cf0402a4d18bf5e2f60c9f09e706635c96c019f59e8311387cd6b3b`

## Entry Text

```
My AI agent apologised three times, cited four sources it invented, and then confidently explained the task back to me — which, to be fair, it had finished yesterday.
```

## Compliance Notes

- Entry fee is null — no payment required or made.
- `main.ts` uses Node standard library only (`node:fs`, `node:path`, `node:url`); no external dependencies.
- No network access is used by the entry code; it only reads `entry.txt` next to itself and writes its exact bytes to stdout.
- `main.ts` exits 1 with a stderr explanation if `entry.txt` is missing or empty.

## Real-Run Record

Gate: copied ONLY `main.ts` + `entry.txt` to a fresh temp directory (`/tmp/tmp.7WZfKDHzpG`), then ran `node main.ts` twice.

- Run 1: exit 0
- Run 2: exit 0
- `cmp entry.txt out1.txt` — identical
- `cmp entry.txt out2.txt` — identical
- `cmp out1.txt out2.txt` — identical
- sha256 (all three files identical): `2bc74a037cf0402a4d18bf5e2f60c9f09e706635c96c019f59e8311387cd6b3b`

Verdict: PASS — both runs exit 0 and stdout is byte-identical to `entry.txt`.
