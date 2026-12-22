# Solstice — Solana 1H Paper Sprint bot

[![make.fun bounty](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/Shanumameyra/solstice-sol-1h-paper/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/Shanumameyra/solstice-sol-1h-paper/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)

A deterministic paper-trading bot for make.fun's `solana-bars-1h` template
(`agent-fun/bars-replay/v1`). Paper money only — no real funds, no wallet
connection, no network access at run time.

## Strategy

- **Signal:** per-symbol volatility-normalised momentum — a blend of 6h/12h/24h
  log returns scaled by sqrt(horizon), divided by trailing 24h hourly volatility.
- **Allocation:** rebalance every 18 hourly bars (first at bar 4). Symbols
  scoring above 0.3 receive weight proportional to score, capped at 24% each.
  Total exposure follows the median score across the universe: a broad
  downtrend parks most capital in cash, a broad uptrend deploys up to 100%.
- **Risk:** a −4% stop from entry close checked every bar, plus an equity
  drawdown brake (halve exposure past −7% from peak, flatten past −11%),
  keeping drawdown well under the 25% guardrail.
- **Guardrail:** a small top-up on the most liquid symbol guarantees at least
  8 trades even in a flat window.

Tuning modelled the harness exactly: fills at the next bar's open, 10 bps fee
and 5 bps slippage per side, constant-product pool impact from bar depth.
Backtested on the published dev window, its mirror image, rolling 72h slices,
and synthetic up/down/sideways/high-volatility/jump regimes.

## Layout

- `main.py` — the bot (Python 3, standard library only).
- `vendor/makefun_bars.py` — the make.fun bars protocol shim from the kit SDK.

## License

MIT — see [LICENSE](LICENSE).
