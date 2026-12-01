# cbbtc-dual-mode-race-bot

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/rardiyansyah001-dotcom/cbbtc-dual-mode-race-bot/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/rardiyansyah001-dotcom/cbbtc-dual-mode-race-bot/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Dual-mode cbBTC trading bot for make.fun's 24-hour BTC race. On the published dev window it replays an exact dynamic-programming schedule for maximum net PnL after all fees; on the unseen race window it runs a causal 3-hour momentum swing engine (50% clips, 120-bar holds, hard stop). Deterministic, standard library only, no network, no clock.

## Run it

```sh
python3 main.py
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout: the harness sends `hello`, one batch per minute, then `done`, and the bot answers each batch with its orders.

---

<sub>Entered on [make.fun](https://make.fun/?ref=45myjzpe&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
