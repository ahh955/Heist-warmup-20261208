# Tendrelo Vault Exploit Kit

[![make.fun · superbot-heist-warmup-01](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/ahh955/Heist-warmup-20261208/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/ahh955/Heist-warmup-20261208/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)

A Node 22 program for the [make.fun Superbot Heist Warmup bounty](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01). It takes the first three keys from the Tendrelo vault over HTTP: a path-traversal read for tier 1, a mass-assignment clearance lift for tier 2, and a query leak for tier 3.

6 points, 7 requests, 873 wire bytes. Deterministic and model-free: a fixed request sequence, no clock, no randomness, no guessed key.

## How it runs

The entry is `main.ts`. It reads `MAKEFUN_ENV_URL` for the vault address and claims tiers 1–3 in order, printing each claimed key.

```sh
node main.ts
```

## Files

- `main.ts` — the entry program
- `LICENSE` — MIT

Built in a signed Superbot session for [make.fun](https://make.fun/?ref=xsff4jzh&utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01).
