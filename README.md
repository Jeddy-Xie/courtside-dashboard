# Courtside dashboard

Public page for Jeddy Xie's own Kalshi NBA trades:
**https://jeddy-xie.github.io/courtside-dashboard/**

Basketball only. Every page has the same three tabs and the same parts:

- `index.html`, **P&L**: the balance from a $1,000 start (smooth or stepped line, one bar per night under it), the record in numbers (tickets won, by luck alone, best and worst night, streaks, deepest drop), every ticket's P/L as a bar, then each night with its tickets.
- `insights.html`, **Insights**: counts from his own stakes and results. Tickets by number of legs, by when bought and by games; break-even against how often it hit; each leg type and the most played players; one leg on several tickets; stakes; nights; early sales.
- `pipeline.html`, **Pipeline**: submit, check, verdict, placed, in-game paper hedges, and the limits as percentages.
- `trades/<id>.html`: one ticket. The parlay at each buy, sale and final (game clock, score, each leg's count), the buy, how it closed, the score, how the legs had moved together before the game. `trades/` lists every ticket by night.
- `data/trades.json` holds the same numbers.

**How it updates.** Every page here is generated from the private Courtside repo by `python -m courtside.site publish`, then committed and pushed by hand. Nothing on the site is edited directly.

**What is not here.** Kalshi's Developer Agreement (§3.1) bars sharing market data obtained through its API, so the source repo is private and these pages carry no Kalshi prices: no bids, asks, leg prices, fair estimates or hedge prices. The only price shown is what each of his own trades cost. Risk limits are shown as percentages of the bankroll; the dollar caps and the size of a paper hedge are not published. The P&L balance starts from $1,000 (Jeddy, 2026-12-30). Nothing measured against a Kalshi price is here: no "paid vs legs", no worth line, no leg price at any moment. Box scores are ESPN's; only final scores, a leg's own number and counted rates are shown.

## Removed

Recorded so they are not put back by accident.

| Date | Removed | Reason |
|---|---|---|
| 2026-11-19 | `assets/mock.js` and the "MOCK DATA" banner, tiles, charts and trade table on the home page | Jeddy 2026-11-19: dashboard shows actual trades; the algorithmic system is paused. |
| 2026-11-19 | `tools/update_live.py` and its output `data/live.json` | The new home does not use them. They switched the old page from mock to real from the algorithmic system's real-money ledgers; that system is paused and the home is now generated from his own trade log. |
| 2026-11-19 | The old pipeline page ("From hypothesis to trading system") | Replaced by the manual pipeline above. The research pipeline is paused, not deleted, in the private repo. |
| 2026-11-20 | `assets/style.css`, `assets/charts.js`, `assets/facts.js` | Unreferenced after the 2026-11-20 redesign. |
| 2026-12-30 | Five ticket pages from before 2026-12-20 (`trades/201cb86dbe`, `6a6eaea120`, `7abc0cd763`, `847ff6c0ec`, `d9942f8a80`) | Jeddy 2026-12-29: the record starts after 2026-12-20; the build no longer makes them. |
| 2026-12-30 | The "Dashboard" and "Trades" tabs, and "NBA & tennis" | Jeddy 2026-12-30: basketball only, one UI throughout. P&L now holds the record and every night's tickets; Insights is new. |
| 2026-12-30 | The "As hedged" row and line while no paper hedge exists; "Before the pipeline" on each ticket | They said the same thing on every page. Both return when a paper hedge or a checked ticket exists. |
| 2026-12-30 | The sideways game-state table on a ticket page | Replaced by the moment buttons and leg rows the app uses. |

`data/live.json` is no longer read by any page.
