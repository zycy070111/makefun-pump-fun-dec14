# Strategy — confirmed-momentum scalper, two tiers (Dec 14 tuning)

Paper money only, on the house `pumpfun-replay` template (10 SOL,
at most 5 open positions, orders capped at 1% of a curve's real SOL
reserves, ~1.25% fees each side plus a fixed tx fee per order).
Ranked by net PnL; a prize needs net PnL above 0, round trips of at
least 0.01 SOL on at least 20 coins, and drawdown at most 50%.

## Thesis

Most fresh pump.fun coins die within minutes, so the bot never buys a
launch. It buys *confirmation*: a coin whose curve already holds real
SOL (2-30 SOL) and whose last ~1200 slots (~8 minutes) show broad,
one-sided buying. That pattern often has one more leg; the bot takes a
slice of it and leaves fast. A second, tiny tier keeps breadth up for
the 20-coin guardrail without risking real size on weak signals.

## What changed for Dec 14, and why

The Dec 13 version was graded locally on this contest's dev kit first:
+0.056 SOL net, but fees were 0.18 SOL of curve fees alone, the win
rate was 24%, and 3 coins made 89% of the gains — the edge is a few
big legs, and everything else is fee bleed. Variants graded on the
same dev window (process driver):

- Tighter take-profit/trailing (+55%, 15% give-back): -0.147 SOL.
  Cutting winners early kills the only thing paying the fees.
- Recent-flow entry confirmation + stricter loose tier: -0.150 SOL.
  Breadth was load-bearing; filtering it out starved the bot.
- Bigger size (0.3 SOL strict): +0.012 SOL. Slippage and fees scale
  faster than the edge.
- Letting winners run (+100% TP, 25% give-back): -0.153 SOL.
- Flow-flip exit on recent sell pressure: -0.265 SOL. Churn.
- **Chosen: hard stop -22% -> -15% and time stop 1200 -> 900 slots:
  +0.047 SOL with max drawdown 1.7% instead of 2.1%.** Losers that
  are going to die usually show it early; leaving sooner keeps almost
  all of the PnL while cutting the tail, and frees the 5 position
  slots for fresher confirmations. Everything else is unchanged —
  the dev window is one small sample, so only the change with a
  mechanism (faster loss-cutting in a fee-heavy, top-heavy game)
  and no PnL collapse was kept.

## Tiers

- **Strict** (0.2 SOL): at least 8 distinct buyers, at least 0.2 SOL
  of buys, buy SOL at least 2.2x sell SOL, largest buyer at most 45%
  of buy volume, implied rise over the window roughly 5-60%.
  Re-entry allowed after a 3600-slot cooldown.
- **Loose** (0.021 SOL, fresh mints only, until 80 distinct coins
  traded): at least 3 distinct buyers, buy SOL at least sell SOL,
  implied rise between -20% and +80%. Sized just above the 0.01 SOL
  round-trip bar: breadth insurance, not a bet.

Candidates rank strict-first, then by buy volume x distinct buyers /
sell volume, preferring mints not yet traded; mint string breaks ties.

## Exits (first trigger wins, sell all)

- Take-profit at +70% over cost.
- Hard stop at -15% (tightened from -22% for Dec 14).
- Trailing give-back: once well in profit, sell if price falls 20%
  from its peak since entry.
- Time stop: held 900 slots (~6 minutes, shortened from 1200)
  without reaching +8%.

## Determinism

No clock, no random, no environment reads. State is a pure function of
the batches seen; identical replays emit identical orders (the local
grader's L1 regrade reproduced the action log byte for byte).
