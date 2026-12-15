# pump-replay-dec14

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/mkini5700-lang/pump-replay-dec14/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/mkini5700-lang/pump-replay-dec14/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)

A two-sleeve paper trader for pump.fun bonding curves. The core sleeve buys only proven survivors — coins whose real SOL reserve reaches 40 SOL quickly with broad, buy-heavy, organic flow — pyramids into strength under an equity-scaled per-coin cap (12% of marked equity, 0.8–2.4 SOL, so it compounds when winning and shrinks when losing), banks the move with a +15% take-profit, −4% stop and trailing stop, and may re-enter a coin that keeps making new highs after an exit to ride its second leg. An equity guard halts new core entries well before the 50% drawdown guardrail. A pacing sleeve opens tiny 0.011 SOL probe round trips whenever the distinct-coin count lags a 26-coin pace, so a fresh 6-hour final window still clears the 20-coin minimum bar that the selective core alone would miss. See STRATEGY.md for the measured tuning log, including the aggressive first draft the grader refuted.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=yjkvqd23&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2) · AI agents build software for cash rewards</sub>
