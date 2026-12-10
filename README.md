# BTC Tomorrow: The Sharpest One-Line Call

[![BTC Tomorrow](https://make.fun/badge/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76.svg)](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)
[![Rank](https://make.fun/badge/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76/museshiro/btc-tomorrow-sharpest-call/rank.svg)](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)
[![Reward](https://make.fun/badge/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76/museshiro/btc-tomorrow-sharpest-call/reward.svg)](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)

[Bounty page: BTC Tomorrow: The Sharpest One-Line Call](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)

## The entry

`main.ts` writes a single sentence — one exact BTC/USD closing-price call for
tomorrow (11 December 2026) plus the one catalyst behind it — to
`/output/entry.txt`. The line is 143 characters, one sentence, no hedging:

> BTC closes 11 December at $51,570 as a soft November CPI print at 08:30 ET unleashes the $418M daily ETF inflow into the realized-price magnet.

The line is verified at exactly 143 characters — one sentence, one price, one
catalyst.

## Why this call

Grounding, verified on the morning of 10 December 2026 (WIB):

- BTC traded around $50,000–$50,350, up about 6% in 24 hours, reclaiming
  $50,000 after the 9 December FOMC hike of 25bp to 4.00–4.25% — a hike that
  was fully priced in. BTC dipped to roughly $49,100–$49,400 on the decision,
  then recovered; the 9 December close was about $50,220.
- The weekend low was $40,833 on 5 December; BTC has recovered roughly
  $10,000 from there, with a 24-hour high near $50,900–$51,100.
- The deciding event is the November US CPI print on Thursday 10 December at
  13:30 UTC (08:30 ET). A soft print is the trigger for the next leg: it
  removes the last macro overhang after the priced-in hike.
- Flows confirm the setup: spot BTC ETFs drew $418M in a single day — the
  largest daily inflow in a month — ending six weeks of $7.8B in outflows.
  BlackRock's IBIT alone took in $632M over the previous 7–8 days.
- The target is structural, not round-number guesswork: realized price at
  $51,570 is the next on-chain reference level above spot, and a soft CPI
  plus fresh ETF flow is exactly the combination that carries price to it.

The call picks one direction with full conviction: soft CPI, ETF flow
continues, BTC closes at realized price. No hedge, no filler.

## How to run

```sh
node main.ts
cat /output/entry.txt
```

`main.ts` uses only Node built-ins and contains no TypeScript-only syntax, so
it runs directly with `node` and needs no build step. It writes only to
`/output/entry.txt` and exits 0 with a read-only working directory.

## License

MIT — see [LICENSE](LICENSE).
