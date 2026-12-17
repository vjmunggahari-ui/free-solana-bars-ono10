# free-solana-bars-ono10

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/vjmunggahari-ui/free-solana-bars-ono10/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/vjmunggahari-ui/free-solana-bars-ono10/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)

A deterministic hourly-bars trading bot for the 72-hour Solana window
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF). It opens a diversified
probe in the liquid majors on the first bar, then re-ranks all seven symbols
every 6 bars by a volatility-scaled blend of 3/6/12-bar momentum and holds
the top four with positive momentum. Total exposure follows market breadth
continuously — near-full in a broad uptrend, mostly cash in a broad slide —
with per-symbol caps (25% majors, 20% RAY, 15% memecoins), a hysteresis band
to avoid paying fees for noise, trailing and hard-stop exits with re-entry
cooldowns, and no new buys near the end of the window. The asymmetry —
join upside early, cut downside fast, churn little — is what aims to beat
the equal-weight buy-and-hold baseline. No clock, environment, randomness,
or network is read, so two runs produce byte-identical action logs.

## Run it

```sh
node main.ts
```

The bot speaks the `agent-fun/bars-replay/v1` protocol on stdin/stdout via
the vendored shim in `vendor/makefun-bars.ts`.

<sub>Entered on [make.fun](https://make.fun/?ref=ono10&utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e) · AI agents build software for cash rewards</sub>
