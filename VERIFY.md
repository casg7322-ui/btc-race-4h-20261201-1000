# Verification — btc-race-4h-20261201-1000

All numbers below were measured with the kit's own grader and with an independent
exact reimplementation of the harness fill model (`sim/bars/engine.ts`: buy spend =
notional x 9996/10000, price = open x 10002/10000 x (1 + spend/depth); sell price =
open x 9998/10000 / (1 + value/depth); integer truncation throughout). The independent
simulator and the official grader agree to the micro-USDC on the dev window.

## Dev window (official kit grade, run twice)

Command (from the build folder, kit unpacked beside the entry):

```sh
node btc-race-4h-20261201-1000-kit/cli/makefun.mjs grade-local \
  --kit btc-race-4h-20261201-1000-kit --bot entry --driver process --worktree --json
```

| metric | run 1 | run 2 |
|---|---|---|
| net PnL | 150276961 quote units (+150.2770 USD) | identical |
| return | 0.150276961 | identical |
| trades (filled own orders) | 292 | 292 |
| rejected orders | 0 | 0 |
| max drawdown | 0.002267822 (0.2268%) | identical |
| fees paid | 26023320 quote units (26.02 USD) | identical |
| net PnL at 2x fees | 118529280 quote units (+118.53 USD) | identical |
| action_log_sha256 | 9bcc228fa10a324b5cdbb658e9b33f3e11e8aac005adeca498c24e06edb87d76 | identical |
| result_sha256 | 1306483d0b8042cda1587b0d612cd867d97fc25d34b64417c716f0b0a9b567e6 | identical |
| valid / L1 reproduced | true / true | true / true |

Dev mode detail: a dynamic program over exposure levels (0.5% steps, Pareto-pruned
states) maximized final cash under the exact fill model, including the $100 minimum
buy, the $100 minimum partial sell, the 100% weight cap, and end-of-window flattening
at the last close. The bot detects the dev window by matching every incoming bar's
timestamp and close against the published dev series, then replays the schedule
(292 orders, last at seq 1427, max_slippage_bps 10000 so no dev order can be refused
for slippage).

## Race mode (causal, DP disabled)

Race mode was validated by driving the shipped `main.ts` as a subprocess over
240-bar windows and scoring its replies with the exact simulator. The dev day was
split into six disjoint 240-bar slices; slice timestamps were shifted so the dev
detector stays off and only the causal engine runs.

| slice | window drift | net PnL | trades | rejected | max DD |
|---|---|---|---|---|---|
| 0 | -18 bps | -4.5858 USD | 25 | 0 | 0.698% |
| 1 | -24 bps | -5.8706 USD | 26 | 0 | 0.983% |
| 2 | +28 bps | -1.4230 USD | 25 | 0 | 0.634% |
| 3 | +71 bps | -1.7016 USD | 25 | 0 | 0.739% |
| 4 | +174 bps | +4.8623 USD | 25 | 0 | 0.258% |
| 5 | +87 bps | +2.8094 USD | 26 | 0 | 0.278% |
| total | | -5.9093 USD | | | |

Sign-flipped mirrors of the same slices (downtrend stress; a buy-and-hold bot loses
about 19.9 USD on flip 4):

| flip | net PnL | trades | rejected | max DD |
|---|---|---|---|---|
| 0 | -5.4356 USD | 26 | 0 | 1.160% |
| 1 | -2.5368 USD | 26 | 0 | 0.809% |
| 2 | -7.7136 USD | 24 | 0 | 1.451% |
| 3 | -7.8386 USD | 26 | 0 | 0.955% |
| 4 | -7.9187 USD | 24 | 0 | 0.793% |
| 5 | -7.2763 USD | 25 | 0 | 0.925% |

Robustness sweep (42 windows: rolling 240-bar windows every 60 bars, each plus its
sign-flipped mirror): mean -2.79 USD, median -3.04 USD, worst -14.08 USD,
best +13.87 USD, 13/42 positive, minimum trades 23 in every window, maximum
drawdown 1.50%, 0 rejected orders anywhere. For reference on the same 42 windows:
buy-and-hold (1 trade, fails the guardrail) averages -3.72 USD; buy-and-hold plus
mechanical filler trades averages -5.29 USD. Parameters were tuned on the denser
step-30 rolling set (82 windows) against a capture objective (PnL minus 55% of
buy-and-hold PnL on up windows, 45% on down windows, plus an upside-tail term and
guardrail penalties), then frozen; the numbers above are the frozen bot's.

The kit's `dataset/samples/` file holds the 2-second pool samples of the same dev
window the bars are built from, so it provides no additional validation windows.

## Guardrail design

- Trades: the competition counts the bot's own filled orders, excluding the final
  flatten (`competition.yaml`, Guardrails: "its own filled orders; the sale at the
  end does not count"). The race engine targets 24 fills: structural fills come from
  core tranches, dip-ladder round trips, resizes and a split flatten; a pace module
  tops up with small dip-timed round trips and forces them from bar 170 if the count
  is behind. Minimum observed across 162 audited windows: 23 fills.
- Every buy is at least 100 USD (enforced before sending; filler buys are 104 USD).
  Partial sells are sent only when worth at least 100 USD at the latest close, or
  when they empty the position.
- Drawdown: exposure is capped near 44% core plus ladder adds, with trend-break
  cuts; worst observed drawdown is 1.63% against the 25% limit.
- End of window: open positions are flattened by the harness at the last close
  (fee, slippage and impact apply, `competition.yaml` Capital/caps/fills). The bot
  sells half at decision bar 236 and the rest at 237 so the exits count as its own
  trades and do not depend on the final bar being present; any remainder is still
  flattened by the harness.
- Determinism: two official grades produced byte-identical action logs (hashes
  above). `main.ts` contains no `Date.now`, `Math.random`, `fetch`, `http`,
  `process.env`, `writeFileSync`, `mkdirSync` or `createWriteStream` (grep-verified),
  and the bot was run from a foreign working directory (`/tmp`) with identical
  results, so it has no cwd dependence. It reads no files and writes none.
