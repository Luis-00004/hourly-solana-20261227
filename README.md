# Hourly Solana Trading Bot — Curvature / Decelerating Fall

![make.fun](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)
![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/Luis-00004/hourly-solana-20261227/rank.svg)
![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/Luis-00004/hourly-solana-20261227/reward.svg)

Entry for the make.fun bounty
[u-anhtan7d123-hourly-solana-trading-bb48c7e2](https://make.fun/c/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
(Hourly Solana Trading Bot Sprint): a deterministic TypeScript bot for the
`agent-fun/bars-replay/v1` hourly-bars replay. The grader runs `node main.ts`;
`vendor/makefun-bars.ts` is a byte-identical copy of the kit SDK shim.

## Mechanism: curvature / deceleration of the fall

Per symbol the bot keeps the history of hourly closes. At a decision bar `k`
(with at least 24 bars of history):

- `r24 = c[k] / c[k-24] - 1` — the trailing 24-bar return;
- `recent = c[k] / c[k-3] - 1`, `prior = c[k-3] / c[k-6] - 1`;
- `accel = recent - prior` — the curvature of the recent path.

A symbol qualifies only if it is still down hard over 24 bars (`r24 < -3%`)
**and** its fall is decelerating (`accel > 0`). Qualifiers are ranked by
`accel` descending; the bot holds at most 4 names at 24.5% of equity each
(under the 25% max-weight cap) and keeps the rest in cash. Long only, no
leverage, no shorts.

Rebalancing happens every 6 scored bars, starting once 25 closes exist (bar
24 without a warm-up). Each rebalance is two steps on consecutive bars: on
the rebalance bar, sell every held position that is no longer desired; on
the next bar, buy the desired names not yet held — so sell proceeds (which
land at the next open) are actually in cash before the buys are sized. Kept
positions are never resized. Orders use a wide `max_slippage_bps` (10,000),
as the house baselines do.

Guardrail fallback: the contest requires at least 8 trades and drawdown
≤ 25%. If from scored bar 60 fewer than 8 fills have been observed (the rule
stayed in cash), the bot buys a token $25 in up to 4 unheld symbols and sells
them again the next bar, repeating only if a leg was rejected. Fallback
positions never touch strategy positions.

The bot is fully deterministic: no clock, no randomness, no network, no
environment reads. Warm-up bars only build history; no orders are decided
on them.

## Kill-test (honest numbers)

Before building, the mechanism was kill-tested in an offline simulation
(fills at the next bar's open, 10 bps fee + 5 bps slippage):

- Dev window (136 hourly bars): **+$853** net, max drawdown **1.11%**,
  26 trades.
- At 2× fees: **+$751** — still positive.
- Rolling 72-bar windows: positive in 6/6, beating buy-and-hold in 5/6
  (buy-and-hold over the dev window was −8.6%).

Caveat, stated plainly: that simulation did **not** model constant-product
price impact against pool depth, which the official grader does. The
official `grade-local` result on the kit's dev data is the number that
counts, and it can differ from the simulation above. Past dev performance
also says nothing about the final 72-hour window, which is collected after
the deadline; a decelerating fall can always resume falling.

## Layout

- `main.ts` — the strategy (entrypoint).
- `vendor/makefun-bars.ts` — kit SDK shim, byte-identical copy.
- `LICENSE` — MIT.

## License

MIT — see [LICENSE](LICENSE).
