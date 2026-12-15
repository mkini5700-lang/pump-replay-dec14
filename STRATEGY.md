# Strategy: paced completion ride, second leg

## The problem

The final window is a fresh 6 hours of pump.fun data; the minimum bar
is a round trip of at least 0.01 SOL on at least 20 coins with max
drawdown at most 50%, and entries under the bar rank below every entry
that meets it. A selective core trades only ~14 coins in the 24h dev
window (~4 in 6h), so this bot runs two sleeves: a selective core that
earns, and a pacing sleeve that guarantees the coin count.

## What was measured before this entry

- Dec-13 entry (same signal, flat 1.2 SOL cap, no re-entry): +0.941
  SOL on the 24h dev window, 39 coins, max drawdown 0.87%, +0.678 at
  2x fees. Its stress copies had a median near zero — part of the dev
  score is that window's particular coins.
- Loosening the 40 SOL reserve gate to 35 or 30 SOL turned dev
  negative; pure velocity entries buy the top of the spike because
  fills land 2 slots late.
- The two local kits share one dev dataset but grade under different
  seeds; seed noise alone moves this bot's score by ~0.2-0.35 SOL.
  Differences smaller than that were treated as noise, not signal.

## First draft of this bot, refuted by the grader

An aggressive rewrite — pyramid at the 1%-of-reserves order cap every
3 slots up to 3.5 SOL per coin, no take profit, widening trail, a
stricter-flow 30-40 SOL second lane, flow-flip exits — graded
**-1.698 SOL** on dev with 1.02 SOL of curve fees. Ablations, one
change at a time on the same kit:

| variant | net PnL (SOL) |
|---|---|
| aggressive draft | -1.698 |
| minus second lane and re-entry | -0.922 |
| per-coin cap back to 1.2 SOL | -0.701 |
| Dec-13 exits (stop -4%, trail arm +10%/drop 4%) | -0.062 |
| + take profit +15% | +0.754 |
| adds back to 0.2 SOL every 5 slots | +0.918 |
| + second lane re-added alone | +0.258 (rejected) |
| + re-entry alone | +1.100 |
| + equity-scaled cap | +1.108 |
| minus flow-flip exit (shipped shape) | +1.157 |

Fees and buying the top are the killers: the take profit and the
small, slow pyramid adds are load-bearing, not timidity.

## Shipped core

Entry, once per leg: real reserves 40-84 SOL reached within 500 slots
of creation, at least 10 trades, at least 5 distinct non-creator
buyers, no single buy over 8 SOL, buy SOL at least 1.5x sell SOL,
price at least 1.15x creation, creator has not sold. First buy at the
1%-of-reserves order cap; pyramid adds of 0.2 SOL every 5 slots while
price holds at or above the first fill, up to an equity-scaled cap
(12% of marked equity at entry, floored 0.8 SOL, capped 2.4 SOL,
halved when equity is under 75% of peak). At most 4 core positions;
the fifth slot is reserved for probes.

Exits, against the first fill: take profit +15%, stop loss -4%,
trailing stop once up 10% (sell 4% below the peak), 4000-slot time
exit, dead-coin exit (no trades for 900 slots and not winning),
instant exit when the creator sells.

Re-entry: after an exit, a coin still holding at least 45 SOL of
reserves, priced at least 2% above our exit after a 40-slot cooldown,
with buys still at least 1.5x sells, may be bought again (max 3
entries per coin). Winners that trail us out often complete
afterwards; the previous bot watched that leg from cash.

Equity guard: no new core entries or adds once marked equity falls
under 62% of its peak or under 6 SOL, keeping the 50% drawdown
guardrail far away.

## Pacing sleeve

When the distinct-coin count lags a pace of 26 coins over the first
5 hours of block time, open one 0.011 SOL probe round trip on the
most liquid eligible curve (3-30 SOL of reserves, age at least 200
slots, at least 3 trades; widening late to 1-40 SOL, 50 slots,
2 trades) and sell it as soon as the buy lands. Quarter-slicing the
dev window showed 26+ coins in every 6h slice for about
0.01-0.02 SOL of total probe cost.

## Measured numbers (grade-local --driver process, 24h dev window)

- Kit seed A: net PnL **+1.157 SOL**, 90% interval +0.410..+2.122,
  104 fills over 39 coins, 40 round trips, win rate 32.5%, max
  drawdown 1.60%, fees 0.288 SOL, +0.847 SOL at 2x fees, guardrails
  met. Reproduced byte for byte across two runs
  (action_log_sha256 d7cc1e18...).
- Kit seed B (same dataset, different seed): net PnL **+0.808 SOL**,
  40 coins, max drawdown 0.91%, +0.502 SOL at 2x fees, guardrails met.
- Stress copies (`grade-local --stress 4`): median -0.45 SOL,
  p10 -0.64, p90 +0.17, 2 of 4 copies lost money, and the dev score
  sits above all 4 copies. Like the Dec-13 entry, much of the dev
  score is this window's particular coins; the median rebuilt copy
  loses a little rather than winning.
- Dec-13 entry on the same two seeds: +0.941 and +0.921 SOL. This
  bot's two-seed mean is slightly higher, but the spread between
  seeds is the honest uncertainty, and the re-entry leg is the main
  source of both the gain and the variance.

## Honest limits

The core trades roughly 2-7 coins in a 6h final window, so the result
depends on whether one or two of them run and whether a second leg
exists to re-enter. The dev window is one 24h sample from November;
the final window is fresh data, the dev score is not a forecast, and
with thousands of entries chasing 10 paid places, no win is claimed.
The equity-scaled cap deliberately accepts more variance when winning
than the flat cap did, because a top-10 finish needs a tail outcome,
not the median one.

Deterministic: no clock, no randomness, no network; BigInt lamports
for money, floats only for price ratios.
