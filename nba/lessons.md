# NBA lessons

Claude's running notes on what works and what doesn't in the daily NBA slates. Each run adds a short dated section; Monday runs add a full weekly review. The season table at the top tracks parlays W-L, profit, pick'ems and CLV by week.

## Season table
| Week | Parlays W-L | Profit | Expected | Pick'ems | Avg CLV |
|---|---|---|---|---|---|
| 5 (Nov 16-22) | 6-2 | +$96.17 | -$10.00 | 18-8 (exp 17.9) | -1.45 pts (3 of 15 measurable legs positive) |
| 6 (Nov 23-29) | 4-1 | +$13.85 | -$6.71 | 12-10 (exp 14.7) | -0.19 pts (4 of 9 legs positive) |
| 7 (Nov 30-Dec 6) | 10-1 | +$176.18 | -$11.90 | 24-16 (exp 26.8) | -1.16 pts (3 of 22 legs positive) |
| 8 (Dec 7-13) | 6-1 | +$129.63 | -$7.60 | 20-14 (exp 21.2) | -3.12 pts (2 of 14 positive; team legs -1.73) |
| 9 (Dec 14-20) | 6-5 | -$139.88 | -$10.40 | 36-19 (exp 35.7) | -2.03 pts (3 of 19 legs positive; team legs -1.73) |
| 10 (Dec 21-27) | 7-3 | -$44.69 | -$9.25 | 36-17 (exp 35.1) | -1.80 pts (8 of 21 legs positive) |
| 11 (Dec 28-, in progress) | 7-1 | +$108.42 | -$8.05 | 22-6 (exp 18.8) | -0.67 pts (5 of 16 positive) |
| **Season (through 12-31)** | **46-14** | **+$339.69** | **-$63.94** | **168-90 (exp 170.2)** | **-1.55 pts (28 of 116)** |

## Starting points (carried over from the NFL routine, 2026-11-17)
- Hit rate first, but very short legs pay too little: the sweet spot is about -250 to -650.
- Same-game pairs cost 20% of profit in the app; spread legs across games.
- Props carry more vig than team markets. See the NBA numbers below.
- Near coin flips (50-58% favorites): take the market favorite unless there's fresh news.

## NBA backtest lessons (2026-11-18, history/nba_backtest.md, 3,969 games)
- NBA legs cost more than NFL legs. At DK close (-150..-500): moneyline -3.6%, alt totals -4.3%, alt spreads -5.3%, prop alt ladders -7.2% (assists) to -9.0% (threes). Nothing is reliably +EV.
- Two-sided main prop lines cost about half as much as the alt ladders (-3.6 to -4.5%). If a parlay needs a prop, use the main line or the rung nearest it, not a deep ladder rung. Threes alt ladders are the most expensive prop leg.
- Use DK's gap to the consensus (`cg`). Team legs 3-5 points cheaper than the other books are about break-even (+0.9%), and 2-3 points cheaper costs -2.3%. Props where DK is pricier than the market cost 10-13%; never use those.
- Morning prices match the close (within 0.1 pt). The 10 AM slate gives up nothing on price, but it carries injury risk, which the late swap has to cover.
- Pick'ems: the de-vigged market is calibrated. Favorites win at their no-vig probability, and the 50-55% band is a coin flip (50.2%).
- FanDuel ladders are about 1 point cheaper than DK's. That doesn't help us, since the app prices at DK, but it's a sign of where DK is soft.

## 2026-11-19 (Thu, week 5): first NBA slate
**Record:** nothing to grade yet. This is the first NBA slate, so there are no earlier slates, pick'ems, `nba/odds/` snapshots or closing files. `nba/history/legs.csv` gains no rows today; the first graded rows come from this slate's snapshot tomorrow.
**What shaped this slate**
- **The backtest held on today's board.** Every leg was priced against the Pinnacle no-vig line (or the de-vigged `cs` median), and every one cost 1-4 points. Props looked 3-7 points *better* than the book under a plain negative-binomial ladder fit. That is the same fit artifact as the NFL lesson. The backtest's measured ladder costs were blended in, and most of the "edge" disappeared.
- **The profit floor binds before the hit-rate target does.** At -250 to -500, a 2-leg parlay needs each leg's fair probability within about 1 point of DK's implied probability. No 3-leg combination cleared 0.97, so I dropped the 3-leg parlay, as the rules allow.
- **Availability beats the cheap price.** DK priced Golden State's alt spreads 3 points cheaper than the other books, the backtest's cheapest leg type. I passed anyway: the Warriors are -15.6 per game without Curry, and their last three losses were by 21, 22 and 38. The model edge came from availability, which favored Memphis.
- **Questionable starters are a veto.** I took no Portland legs and no Minnesota props: Avdija, Camara and Kuminga are all questionable.
- **Concentration:** both parlays need Memphis to cover (+3.5 and +5.5). That's a known correlation, accepted because no other game had a team leg that cleared the floor. Watch whether this pattern repeats; if it does, publish fewer parlays rather than stacking one game.

## 2026-11-20 (Fri, week 5): grading the first slate
**Record (2026-11-19-nba):** parlays 2-0 (+$29.39 on $50, +$60.30 on $100; total +$89.69 against an expected -$1.10). Legs 4-0: team 3-0 (two MEM alt spreads, one NYK alt team total Under), props 1-0 (Towns 11+ reb, big). Pick'ems 4-0 (0.51 NYK, 0.72 MEM, 0.77 POR, 0.88 SAS), all market favorites.
**Luck or skill:** mostly luck. Expected profit was about -$1, and CLV was negative. MEM +3.5 -1.6, NYK TT u117.5 +0.6, Towns 10.5 -4.5, MEM +5.5 -1.6 (avg -1.8 pts; 1 of 4 positive). Memphis covered by 28 even after Edey was ruled out late. The market had moved against both Memphis legs on that news, and Towns' line slid from 13.5 to 12.5 for no news reason. One night proves nothing; keep tracking CLV.
**Line history:** graded 4,061 rows from the 2026-11-19 snapshot. 93 prop rungs were void because the player sat (Edey, Jerome, Turner, Kuzma, Jaquez); 400+ prop rows were for players DK listed who didn't play. Calibration table (one night, 4 games):

| Bucket | Team n / hit / implied | Props n / hit / implied |
|---|---|---|
| -150..-249 | 132 / 65.2 / 65.8 | 216 / 64.8 / 65.0 |
| -250..-399 | 112 / 81.2 / 75.7 | 139 / 72.7 / 75.6 |
| -400..-649 | 98 / 90.8 / 83.0 | 98 / 87.8 / 83.3 |
| <=-650 | 100 / 92.0 / 90.8 | 211 / 91.0 / 92.4 |

The team -400..-649 bucket technically passes the ">=60 legs, >2 SE" test (2.7 SE). It is NOT applied: every rung in it comes from the same 4 final margins, so the effective sample is 4 games, not 98 legs. Revisit once 60+ distinct games are graded.
**What changed today**
- **Walk-forward test of the team model.** For 142 November games fit on prior data only, model RMSE was 15.4 against 14.5 for the closing line, and every blend weight made the close worse. Team-model weight is now 10% (it was 25%); team fair prices are essentially the sharp market plus the backtest `cg` blend.
- **Backtest blend for every leg:** fair = 50% model-shaded market + 50% (DK implied x (1 + the backtest ROI for that leg's `cg` bucket)). The previous slate did this for props only. It rewards team legs where DK is 3-5 points cheaper than the other books (+0.9% in the backtest) and haircuts the prop-ladder fit artifact.
- **Stable-role veto applied:** Scottie Barnes is off the injury report, but he has missed 5 of Toronto's last 7 games, so no Barnes props despite Barrett being out.
- **Concentration lesson applied:** the only 3-leg parlays that cleared the floor reused the same games as both 2-leg parlays (Brooklyn in all three). The 3-leg is dropped, and the two 2-leg parlays use 4 different games.
- **Team-specific blowout tails, as an adversarial check:** Charlotte had failed the spread by 13+ in 5 of 14 games (league rate 17%), so its +19.5/+20.5 legs were dropped even though DK was 3.5 points cheapest there. Brooklyn's tail (4/14 vs 18%) was accepted at market. Track whether these team-tail vetoes save or cost legs.
- **Morning movement on alt cushions:** in 45 minutes the other books shortened Phoenix, and Utah +16.5's DK edge went from +3.0 to +2.1. A `cg`-driven leg can lose its edge before publish, so always re-pull before finalizing.

## 2026-11-21 (Sat, week 5): grading 2026-11-20-nba
**Record:** parlays 2-0 (#1 $50: BKN +17.5 ✓ lost by 2, UTA +15.5 ✓ lost by 10, +$24.35; #2 $50: Eason 4+ reb ✓ (6), SAC +29.5 ✓ lost by 2, +$26.65). Total +$51.00 against an expected -$2.85. Legs 4-0: team 3-0 (all underdog alt-spread cushions with DK 2-3 points cheaper), props 1-0 (Eason, wing). Pick'ems 6-3: misses were DET 0.70 (Toronto won by 3 without Barrett: variance), CHI 0.56 (coin flip, market favorite lost) and HOU 0.53 (the late flip from DEN to HOU after Sengun/Adams were cleared; Denver won by 9). Week pick'em calibration: 13 picks, expected 9.0 wins, actual 10.
**Luck or skill:** luck again. CLV on the four legs: BKN -2.8, UTA -0.5, Eason -5.8 (Sengun and Adams were cleared, so his rebound share fell), SAC -0.3. Week to date: 1 of 8 legs closed in our favor, average -2.1 points. Four wins on eight legs against an expected profit of about -$4 is not evidence of edge. The cushions keep hitting because these are 78-87% legs, not because the price was good.
**Lesson on the late flip:** the HOU flip followed Pinnacle by 1-2 points on a coin flip. That's fine as a rule (follow fresh news and the sharp book), but don't read anything into one loss: a 52% pick loses 48% of the time.
**Line history:** graded 10,062 rows from the 2026-11-20 snapshot (189 prop rungs void for DNPs). Two-night calibration (team n / distinct games / hit / implied; props n / distinct player-games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 439 / 13 / 62.0 / 65.8 | 779 / 150 / 61.6 / 64.9 |
| -250..-399 | 363 / 13 / 76.3 / 75.8 | 483 / 148 / 72.5 / 75.8 |
| -400..-649 | 312 / 13 / 85.9 / 83.1 | 372 / 144 / 82.3 / 83.2 |
| <=-650 | 328 / 13 / 93.9 / 90.9 | 778 / 148 / 90.5 / 92.4 |

Props trail their implied rate in every bucket (by 0.9 to 3.4 points, across about 150 player-games each). That matches the backtest's 5-9% prop cost. Team rungs sit at or above implied, but only 13 games stand behind them. No shading applied yet: the prop gap is within 2 SE per bucket once you count player-games instead of rungs. Picked legs: 8-0 against a summed fair of 6.36.
**What shaped the 11-21 slate**
- **Team-tail veto, applied again:** the Clippers (+15.5, DK 3.1 points cheaper) failed the spread by 16+ in 4 of 14 games, and the Pelicans (+30.5) in 4 of 17 with a 40-point worst. Both were cut even though DK was cheapest there, the same rule as Charlotte on 11-20.
- **B2B rest rule:** New Orleans sat Zion and Murphy on the second night of a back-to-back on Nov 9, so no Pelicans props tonight. Sacramento is on its first back-to-back of the season (no history), and Boston has Tatum (rest) and White questionable, so no props from that game either.
- **Model dispersion check:** the prop model's mean is unbiased against the main lines (median projection minus line: points +0.1, rebounds +0.1, assists +0.1, PRA -0.2). The ladder "edges" come almost entirely from dispersion. That's why the model only gets 30% weight before the 50% backtest blend.
- **Concentration:** 6 games, but only four legs on the board cleared the floor after vetoes (Towns, SAC cushion, MEM cushion, NOP/SAS Under). Two 2-leg parlays on four different games; the 3-leg is dropped again, since any 3-leg would reuse games from both 2-legs.

## 2026-11-22 (Sun, week 5): grading 2026-11-21-nba
**Record:** parlays 2-0. #1 ($50): Josh Hart 7+ reb (late swap for Towns) ✓ (8), Memphis +17.5 ✓ (lost by 9): +$38.52. #2 ($50): Sacramento +28.5 ✓ (won outright 97-96), Pelicans-Spurs Under 247.5 ✓ (205): +$16.91. Day +$55.43 against an expected -$3.18. Legs 4-0: team 3-0 (two alt-spread cushions, one alt total Under), props 1-0 (Hart, guard). Pick'ems 4-2: misses were POR 0.51 (the late flip after Towns and Anunoby were ruled out; the Knicks won by 1) and BOS 0.85 (Sacramento won by 1 with Tatum and White out; variance, the market had BOS at 85%). Week to date: 19 pick'ems, expected 13.4 wins, actual 14.
**Week to date (Mon-Sun board, 3 slates):** parlays 6-0, +$196.12 vs an expected -$7.13. Legs 12-0 against a summed fair of 8.86: team 9-0, props 3-0 (big, wing, guard). This is a lucky run, not proof of edge: expected profit is still slightly negative and CLV is still negative.
**CLV:** MEM +17.5 0.0, NOP/SAS Under 247.5 -1.8, SAC +28.5 +0.4; Hart was swapped in near tip, so its CLV is 0 by construction and isn't counted. Week: 2 of 11 measurable legs closed in our favor, average -1.6 points. Alt-total Unders and the underdog cushions keep closing slightly against us. DK being cheaper than the other books (`cg`) has been a better guide than the morning number itself.
**Line history:** graded 5,836 rows from the 11-21 snapshot (488 prop rungs void for DNPs: Towns, Anunoby, Murphy, Washington and others). Three-night calibration over 19 games (team n / games / hit / implied; props n / player-games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 646 / 19 / 60.2 / 65.8 | 1098 / 211 / 60.4 / 64.9 |
| -250..-399 | 536 / 19 / 71.8 / 75.9 | 677 / 205 / 72.5 / 75.7 |
| -400..-649 | 453 / 19 / 80.1 / 83.1 | 521 / 201 / 82.3 / 83.2 |
| <=-650 | 479 / 19 / 90.0 / 91.0 | 1078 / 207 / 90.9 / 92.3 |

Both groups now trail implied in every bucket (team by 1-5.6 points, props by 0.9-4.5). By family, the spread rungs (mostly underdog cushions) hit 88.5% against 81.8% implied, while totals rungs (67.4 vs 78.0) and team totals (66.5 vs 73.4) trail. That's only 19 games of final scores, so no shading is applied (the effective sample is 19, far short of the 60 required). Picked legs: 12-0 against a summed fair of 8.86.
**What shaped the 11-22 slate**
- **Team-tail veto, again:** Golden State's alt spreads were the cheapest legs on the board (DK 3-5 points under the other books, at about break-even by the backtest). Since Curry went out, though, the Warriors have lost four straight by 21, 22, 28 and 38, failing the spread by 16+ every time. Same rule as CHA, LAC and NOP: the cheap price doesn't pay for a live blowout tail.
- **Stars-questionable veto:** OKC@MIA (SGA and Giannis both questionable) gets no legs. The OKC +14.5 cushion was 3.3 points cheap at DK, but its value depends on SGA playing.
- **Back-to-backs:** DAL, NYK and BOS are all on the second night. Dallas and New York had not filed injury reports by morning, and NYK has Towns, Anunoby and Clarkson questionable, so there are no props from DAL@UTA or IND@NYK and no NYK/IND/DAL sides.
- **Team-first rule binds hard:** with only four legs in two parlays, 60% team legs means at most one prop, which forces most of the slate onto team cushions.
- **Morning `cg` edges decay:** between 15:06 and 15:49 UTC, DK shortened its Washington cushions faster than the other books (`cg` +3.1 → +2.4 on +19.5), which killed the planned WAS +19.5 / Okongwu parlay. This is the second time (Utah on 11-20). Build from the second pull, never the first.
- **Concentration, forced:** the only two parlays that cleared the floor both need the BOS@GSW Over (192.5 and 194.5). It's accepted only because the slate minimum is two parlays. Both are staked at $50. Track whether shared-leg slates hurt; if they do, propose to the owner that one parlay be allowed when only one clears.

## 2026-11-23 (Mon, week 6): week 5 review and grading 2026-11-22-nba
**11-22 record:** parlays 0-2 (-$100 against an expected -$2.90). #1 WAS +14.5 ✓ (won by 20) + BOS@GSW Over 192.5 ✗ (88-87, total 175). #2 Okongwu 12+ ✗ (6 pts in 29 min, 3-9 FG, 1-4 3PT) + Over 194.5 ✗. Pick'ems 4-3: missed DET 0.55 (coin flip), ORL 0.64 (Washington won by 20) and BOS 0.73 (Golden State won by 1).
**Why the misses:** the BOS@GSW total closed 211.5 at ESPN and finished 36 under, with both teams shooting poorly; Boston scored 12 in the fourth. The Over was priced fairly (CLV -0.1 and +0.3), so that is mostly variance, but it was **one game sinking both parlays**: the shared leg turned a 1-of-2 day into 0-2. Okongwu was a cold shooting night with Flemings active (the publish note's upside case didn't happen), and the market moved 3.4 points against him before tip.

### Week 5 review (Nov 16-22; full report in nba/reports/2026-11-23-week.md)
- **Parlays 6-2, +$96.17 vs an expected -$10.00.** The owner's weekly board total isn't visible from the repo, so the head-to-head result is unknown here.
- **Legs 13-3 (summed fair 12.04).** Team legs 10-2 (83.3%) against 83.0% average implied and 81.7% fair: exactly at price. Props 3-1 (75%) against 73.1% implied. Position groups: guard 1-0 (Hart), wing 1-0 (Eason), big 1-1 (Towns ✓, Okongwu ✗).
- **Stake tiers:** $50 parlays 5-2 (+$35.87); $100 1-0 (+$60.30). No $150/$200.
- **Rest:** 11 of 16 legs involved at least one team on a back-to-back; both losing team legs were in a game with a B2B team (Boston).
- **Pick'ems 18-8 against 17.9 expected.** By confidence: 0.50-0.58 2-4 (exp 3.2), 0.58-0.65 2-1 (1.9), 0.65-0.75 6-2 (5.5), 0.75+ 8-1 (7.4). Calibrated; coin flips are coin flips.
- **CLV by market group:** alt-spread cushions -0.9 pts (8 legs, 1 positive), totals and team totals -0.2 (4 legs, 2 positive), props **-4.6** (3 legs, 0 positive). Overall -1.45, 3 of 15 positive.
- **Leg-cost check (backtest `cg` buckets):** team cg 3-5 went 4-2 (both losses the BOS Overs), cg 2-3 4-1, cg <2 5-0. Far too few legs to judge against the +0.9%/-2.3% bucket costs; keep tallying.
- **Underdog/fade scorecard:** no pick'em or moneyline leg differed from Pinnacle by more than 3 points, so nothing to score yet.
- **Line history (26 games, 4 snapshots):** team rungs trail implied in every bucket (-150..-249 61.9 vs 65.8; -250..-399 73.4 vs 75.9; -400..-649 80.7 vs 83.1; <=-650 89.8 vs 90.9), props too (59.7/65.0, 72.2/75.7, 81.1/83.1, 90.2/92.4, about 280 player-games per bucket). By family, alt-spread rungs hit 87.8% vs 81.9% implied while totals (69.7 vs 78.0) and team totals (68.1 vs 73.4) trail; rebounds (76.9 vs 77.0) and assists (74.0 vs 74.0) ladders hit at price while points (74.7 vs 79.6), threes (69.2 vs 75.7) and the points combos trail by 3.5-6.5. The largest prop bucket gap is 1.9 SE over player-games, short of the 2-SE rule, and team buckets rest on only 26 games, so **no shading yet**.

**What changes from week 6**
1. **No game in two parlays.** 11-22 showed the cost: one 175-point game took both parlays. Sharing a game is now a last resort, used only to reach the slate minimum, at $50, and flagged in the note. The weekly report asks the owner (via nba/notes.md) whether a single parlay should be allowed on those days.
2. **Props: smaller role, cheaper families.** Props closed 4.6 points against us on average (0 of 3 positive), and points/threes/combo ladders trail implied in the line history while rebounds/assists hit at price. Use at most the one prop the variety rule asks for, prefer rebounds/assists or a rung well below a stable starter's median, require `cg` >= +2 and prefer +3 or more.
3. **Alt totals get a higher bar** (totals rungs 69.7% vs 78.0% implied over 26 games): use one only when it is clearly the best leg left, and never two in one game.
4. Stakes stay at $50 until something clears EV >= -1%: expected profit has been negative every day, and the 13-3 legs were close to price.

## 2026-11-24 (Tue, week 6): grading 2026-11-23-nba
**Record:** parlays 1-1 (-$35.18 against an expected -$2.50). #1 ($50) ✗: Sacramento +26.5 ✓ (lost by 16), Brook Lopez 8+ pts ✗ (3 pts on 1-3 FG in 21 minutes). #2 ($50) ✓: Chicago +23.5 ✓ (won outright by 14), Indiana +20.5 ✓ (won by 5): +$14.82. Legs 3-1: team 3-0 (three underdog alt-spread cushions), props 0-1 (Lopez, big). Pick'ems 6-4 against 7.17 expected.
**Why the misses:**
- **Lopez:** not a blowout (Houston won by 12), not foul trouble (0 fouls), not a minutes cut (21 minutes, at the low end of his 19-29 range). He took only 3 shots. That's a usage and variance loss; his 7-, 7- and 2-point games were already in the log, and the 0.77 fair priced them. CLV was +0.3, so the price was fine. Season props are now 3-2, and both prop losses were bigs' points rungs (Okongwu, Lopez).
- **Pick'ems:** PHI 0.56 (Embiid ruled out at 22:49 UTC; Pinnacle closed 51.6%, a coin flip), OKC 0.62 (five OKC rotation players ruled out around 19:00 UTC, but the line held at 63% with SGA available; Indiana won by 5), TOR 0.77 and CLE 0.73 (Milwaukee by 5, Chicago by 14 on a back-to-back). None was foreseeable at 10 AM. All ten were market favorites.
**CLV:** SAC +26.5 +2.9, Lopez +0.3, CHI +23.5 -1.3, IND +20.5 +0.2. Average +0.5, 3 of 4 positive: the first slate with positive average CLV. Season: 6 of 19 measurable legs positive, average -1.1.
**Underdog/fade scorecard:** still empty (no pick'em differed from Pinnacle by more than 3 points).
**Line history:** +10,391 graded rows from the 11-23 snapshot (448 prop rungs void for DNPs). 37 games now graded. Calibration (team n / games / hit / implied; props n / player-games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 1210 / 36 / 62.3 / 65.8 | 2080 / 404 / 60.2 / 65.1 |
| -250..-399 | 1016 / 36 / 74.1 / 75.9 | 1260 / 391 / 73.1 / 75.7 |
| -400..-649 | 861 / 36 / 81.0 / 83.1 | 1012 / 372 / 80.6 / 83.2 |
| <=-650 | 907 / 36 / 89.4 / 90.9 | 2034 / 394 / 90.5 / 92.4 |

- **First shading applied:** props at -150 to -249 hit 60.2% against 65.1% implied over 404 player-games, 2.06 SE below. From today, every prop leg in that bucket gets fair = 50% model fair + 50% (DK implied x 60.2/65.1), still capped at 6 points from the market. In practice this takes nearly every prop at that price out of the >= 0.65 pool. No other bucket passes 2 SE (team buckets rest on 36 games).
- **By side:** the totals gap is all Overs. Over rungs at -400..-700 hit 71.2% vs 83.9% implied, while Under rungs hit 84.5% vs 84.0%. Underdog alt-spread cushions hit 91.3% vs about 85%, and favorites' alt spreads trail (74.1 vs 83.2, 12 games). Only 36 games stand behind this, so it's a lean, not a rule: prefer Unders and dog cushions to Overs and favorite alt spreads.
- **Picked legs:** 16-4 against a summed fair of 15.41 (20 legs; the overconfidence test needs 60).
**What shaped the 11-24 slate:** only three games, so the "no game in two parlays" rule allows one 2-leg parlay (the section 1 minimum for 2-3 games is 1). With one 2-leg parlay, the 60% team-leg rule means both legs are team legs, so there is no prop today even though 4b asks for one; leg cost wins (section 4b).
- **Slate:** one $50 parlay, Pistons-Magic Under 230.5 (-550) + Washington +26.5 (-660): P 0.722, EV -1.7%, both legs in the team `cg` 3-5 bucket. DK cut the WAS rung from -680 to -660 at the final check while the other books held, the first time this week a DK `cg` edge grew before publish instead of shrinking.

## 2026-11-25 (Wed, week 6): grading 2026-11-24-nba
**Record:** parlay 1-0 ($50): Pistons-Magic Under 230.5 ✓ (final 104-86, total 190) and Washington +26.5 ✓ (lost by 15): **+$18.04** against an expected -$0.85. Legs 2-0, both team legs in the backtest's `cg` 3-5 bucket. Pick'ems 2-1: DET 0.56 ✓, BOS 0.78 ✓, DEN 0.71 ✗ (Dallas won by 19 in Denver after P.J. Washington was upgraded to available; Pinnacle closed DEN at 71%, so this was variance, not missed news).
**Week 6 to date (3 slates):** parlays 2-1, -$17.14 against an expected -$3.35. Legs 5-1 (team 5-0, props 0-1). Pick'ems 8-5 against 9.2 expected.
**CLV:** Under 230.5 +0.9, WAS +26.5 -0.5. Week 6: 4 of 6 legs positive, average +0.4 points. Season: 8 of 21 measurable legs positive, average -1.0 (it was -1.1).
**Underdog/fade scorecard:** still empty. No pick'em has differed from Pinnacle by more than 3 points.
**Leg-cost tally:** team legs with `cg` 3-5 are now 6-2 this season (both losses were the 11-22 BOS@GSW Overs); `cg` 2-3 4-1; `cg` <2 5-0.
**Line history:** +3,262 graded rows from the 11-24 snapshot (215 prop rungs void for DNPs). 40 games are now graded. Calibration (team n / games / hit / implied; props n / player-games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 1310 / 39 / 61.6 / 65.8 | 2269 / 439 / 60.5 / 65.1 |
| -250..-399 | 1099 / 39 / 73.1 / 75.8 | 1374 / 424 / 73.4 / 75.7 |
| -400..-649 | 937 / 39 / 79.7 / 83.1 | 1096 / 403 / 80.2 / 83.2 |
| <=-650 | 984 / 39 / 88.1 / 90.9 | 2223 / 429 / 90.1 / 92.4 |

- **Prop shading kept:** props at -150..-249 are still 2.04 SE below implied over 439 player-games, so the 50/50 blend with DK implied x 60.5/65.1 stays in place (the ratio was 60.2/65.1). No other bucket passes 2 SE. Team buckets rest on only 39 games.
- **By family, -150..-700:** spread rungs hit 80.1% vs 75.2% implied, and Under rungs hit at price (74.1 vs 75.1). Over rungs (61.5 vs 74.8) and team totals (67.8 vs 73.4) still trail. Among props, rebounds+assists (73.0 vs 74.4) and assists (68.6 vs 69.6) are nearest to price; threes (65.1 vs 71.0), steals and blocks are worst. This is still a lean (dog cushions and Unders over Overs), not a rule.
- **Picked legs:** 18-4 against a summed fair of 17.11 (22 legs; the overconfidence test needs 60).
**What shaped the 11-25 slate**
- **Nine games, still only two parlays.** Only three games had team legs with DK 3+ points cheaper than the other books (SAC, LAC and POR cushions). Every other game's best leg cost 2.5-4%, so a 3-leg parlay could clear the floor only by reusing a game, which the week-6 rule forbids.
- **Questionable-star vetoes:** no team legs in CLE@NYK (Towns, Hart, McBride questionable), MIA@PHI (Giannis questionable, Embiid doubtful) or SAS@POR. Portland's +12.5 cushion was DK-cheap, but San Antonio is only -2.5 after being -8.5 to -19.5 in recent games, which means the line assumes Wembanyama and/or Fox might sit. If they play, the cushion is much worse.
- **LAC tail veto lifted, and tracked:** the Clippers failed the spread by 16+ in 4 of 16 games. That's within 1 SE of the league's ~17%, and the LAC +15.5 cushion vetoed on 11-21 covered anyway. With DK 3.6 points under every other book, the cushion is in. If it loses to a blowout, reinstate the veto.
- **One short prop leg instead of a points rung:** Holiday's P+R 10+ (11+ in each of his last 12) beat his points rungs on hit rate. Points ladders trail implied in our line history.
- **Slate:** two $50 parlays: Kings +20.5 / Holiday P+R 10+ (P 0.746, EV -2.2%) and Clippers +21.5 / Suns +23.5 (P 0.731, EV -2.8%).

## 2026-11-30 (Mon, week 7): week 6 review and grading 2026-11-25-nba
**11-25 record:** parlays 2-0. #1 ($50): Kings +24.5 ✓ (late swap; lost by 19) and Jrue Holiday P+R 10+ ✓ (17): +$14.56. #2 ($50): Clippers +21.5 ✓ (lost by 18) and Suns +23.5 ✓ (lost by 12): +$16.43. Day: **+$30.99** against an expected -$3.34. Legs 4-0. Pick'ems 4-5: missed MIA 0.51, CHA 0.57, OKC 0.52, MIL 0.53 (four coin flips) and SAS 0.58. Hit NYK 0.59, MEM 0.70, HOU 0.75, GSW 0.69.
**CLV (11-25):** Holiday -1.9, LAC -1.6, PHX -0.7. The SAC swap was placed at the close, so it isn't counted.
**No slates on 11-27, 11-28 or 11-29.** Games were played on all three days, but nba/picks.json has no slates for them, so the morning routine apparently didn't run. It's flagged in the weekly report.

### Week 6 review (Nov 23-29; full report in nba/reports/2026-11-30-week.md)
- **Parlays 4-1, +$13.85 against an expected -$6.71** (all $50). Legs 9-1 against a summed fair of 8.57. Team legs 8-0 (86.9% average implied; seven dog cushions and one alt-total Under). Props 1-1 (Holiday ✓, guard; Lopez ✗, big). No wing legs this week.
- **Rest:** 2 of 10 legs were in games with a back-to-back team (CHI and IND on 11-23), and both hit.
- **Pick'ems 12-10 against 14.66 expected.** Near coin flips went 1-5 (season 3-9 against 6.4 expected; about a 7% chance by luck). The backtest's 50-55% band won 50.2% over 502 games, so the market-favorite rule stays. This row is watched at 30+ picks.
- **CLV:** week -0.19 (4 of 9 positive). Cushions -0.17, Under +0.9, props -0.8. Season -0.98 (7 of 24).
- **Leg-cost tally (season):** team `cg` 3-5 9-2, 2-3 5-0, 1-2 1-0, <1 3-0; props `cg` 3-5 2-0, 2-3 1-2, 1-2 1-0. Team legs are 18-2 against about 84% implied; props are 4-2 against about 77%.
- **Underdog/fade scorecard:** still empty.
- **Line history:** +9,666 graded rows from the 11-25 snapshot (285 prop rungs void for DNPs). 49 games graded. Props at -150..-249: 60.8% hit vs 65.1% implied over 544 player-games, -2.09 SE, so **the prop shade stays** (now x 60.8/65.1). No other bucket passes 2 SE. Dog spread rungs 82.5% vs 76.2% implied; Over totals 61.9 vs 74.8; Under totals 76.9 vs 75.1. Picked legs 21-4 against a summed fair of 20.6.
- **Changes:** none to the core. DK-cheap dog cushions plus at most one stable-floor prop keep working at about market price. Points rungs on low-usage bigs are avoided; high-usage scorers listed as F/C (like Davis) are judged on their own floors.
**What shaped the 11-30 slate**
- **A back-to-back day:** 10 of 14 teams are on the second night, and 7 hadn't filed their injury reports by 11 AM ET. No props from teams that have rested players on back-to-backs this season (DET, OKC, LAL, HOU, BOS, MIL, NOP). No Lakers or Rockets legs.
- **The morning DK edge decayed again:** Washington's cushions went from `cg` +3.2..+3.8 to +0.7..+1.6 between 15:07 and 16:03 UTC, and so did George's 10+ (+3.1 to +1.8). This is the third time (UTA 11-20, WAS 11-22, WAS 11-30). Building from the second pull saved a bad leg again.
- **Unknown star status handled by depth:** the DET +15.5 cushion is kept because it still prices about 86% if Cunningham sits and the line moves 3 points.
- **Slate:** $100 Pistons +15.5 / Bucks +28.5 (P 0.772, EV -0.9%, the first parlay inside the $100 band since week 5) and $50 Anthony Davis 15+ / Nets +22.5 (P 0.725, EV -2.9%). Two parlays on four different games. No 3-leg parlay: only four games had legs that clear the floor.

## 2026-12-01 (Tue, week 7): grading 2026-11-30-nba
**Record:** parlays 2-0. #1 ($100): Pistons +15.5 ✓ (won by 13) and Bucks +28.5 ✓ (lost by 7): +$28.35. #2 ($50): Anthony Davis 15+ ✓ (20) and Nets +22.5 ✓ (lost by 8): +$16.94. Day **+$45.29** against an expected -$2.35. Legs 4-0 (team 3-0, wing prop 1-0). Pick'ems 6-1 against 4.48 expected; the only miss was SAS 0.84 (Milwaukee won by 7 after Wembanyama, Harper and others sat on the back-to-back).
**CLV:** DET +15.5 +2.3, MIL +28.5 +6.1, AD -1.3, BKN +22.5 -2.5. Average +1.15, 2 of 4 positive. Season 9 of 28 positive, average -0.68 (it was -0.98). Dog cushions moved toward us when the favorite rested stars (MIL), and away from us when the favorite was healthy (BKN).
**Leg-cost tally (season):** team `cg` 3-5 now 12-2; props `cg` 2-3 2-2.
**Line history:** +6,916 graded rows from the 11-30 snapshot (1,005 prop rungs void: a back-to-back night where Wembanyama, Harper, Murray, Gordon, Braun, Murphy, Huerter, Jaquez, LaVine, George and others sat). 56 games graded. Calibration (n / games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 1857 / 55 / 62.7 / 65.8 | 3188 / 619 / 61.1 / 65.1 |
| -250..-399 | 1550 / 55 / 74.6 / 75.8 | 1930 / 594 / 73.2 / 75.7 |
| -400..-649 | 1316 / 55 / 81.7 / 83.1 | 1509 / 566 / 80.4 / 83.3 |
| <=-650 | 1426 / 55 / 89.3 / 91.0 | 3124 / 601 / 89.9 / 92.4 |

- **Prop shade kept:** -150..-249 props are -2.11 SE (ratio now 61.1/65.1).
- **New prop shade:** props at -650 and shorter now hit 89.9% against 92.4% implied over 601 player-games, -2.24 SE. From today those legs also get fair = 50% model + 50% (DK implied x 89.9/92.4), within the 6-point cap. Very short prop rungs were already rare in our parlays; this makes them rarer.
- **By family (-150..-700):** dog spread rungs 82.0% vs 76.1% implied (55 games), favorites' spread rungs 63.4 vs 70.9, Overs 63.3 vs 74.8, Unders 77.3 vs 75.1, team-total Overs 65.4 vs 73.2. Still a lean, since team buckets rest on 55 games: dog cushions and Unders, not Overs.
- **Picked legs:** 26-4 against a summed fair of 24.1 (30 legs; the overconfidence test needs 60).
**What shaped the 12-01 slate**
- **One cheap game.** Only the Bulls cushions (+13.5 to +22.5) had DK 3+ points cheaper than the other books. Every other team leg cost 2-3 points (backtest -2.3%), and two of those can't clear the 0.97 floor together (0.95). So for the section 1 minimum of two parlays on an 8-game day, **both parlays use a Knicks-Bulls rung**. That breaks the week-6 "no game in two parlays" preference, which allows it only as a last resort at $50; both are $50. If the Bulls lose by 18+, both parlays lose; a 16-17 point loss splits them. The owner can say in nba/notes.md whether a single parlay is preferred on days like this.
- **The morning DK edge decayed a fourth time:** between 15:07 and 15:51 UTC DK moved Memphis +17.5 from -620 to -660 (`cg` +2.1 to +1.4) while the other books held, which knocked it out (floor 0.978 to 0.968). DK moved Bulls +17.5 the other way (`cg` +2.7 to +3.0). Building from the last pull saved a bad leg again.
- **Clippers cushion used despite the tail:** LAC has missed the spread by 16+ in 4 of 19 games (21%, vs about 15% implied by +21.5). With Memphis gone it was the only other leg that clears the floor. If it loses to a blowout, veto LAC cushions until the Clippers' tail rate falls back toward the league's.
- **No prop:** the best qualifying props (Dillon Brooks 10+, McDaniels 12+, Nembhard 10+, all `cg` +3.2..+3.4) cost about 2.7% each, and none fits under the floor except next to a Bulls rung, which would mean a third use of that game. Brook Lopez P+A 10+ (-313, EV -0.9%) would clear next to a Bulls rung, but he is a 25-minute big whose points rungs have lost for us before. Variety rule 4b yields to leg cost.
- **Odds cache:** the 15:23 pull returned the 15:07 event groups unchanged (cached), so the 15:51 pull was the real second look.
- **Slate:** $50 Bulls +15.5 / Raptors +22.5 (P 0.641, 0.972 x payout) and $50 Bulls +17.5 / Clippers +21.5 (P 0.661, 0.976 x payout).

## 2026-12-02 (Wed, week 7): grading 2026-12-01-nba
**Record:** parlays 2-0. #1 ($50): Bulls +15.5 ✓ (won outright by 6) and Raptors +22.5 ✓ (lost by 5): +$25.82. #2 ($50): Bulls +17.5 ✓ and Clippers +21.5 ✓ (won by 10): +$23.80. Day **+$49.62** against an expected -$2.60. Legs 4-0, all underdog alt-spread cushions (team `cg` 3-5: 2-0; `cg` 2-3: 2-0). The shared-game risk (both parlays on Knicks-Bulls) didn't bite because Chicago won outright.
**Pick'ems 3-5 against 5.00 expected.** Hits: PHI 0.62, MIA 0.52, HOU 0.67. Misses: CLE 0.59 (Harden ruled out late; Pinnacle closed CLE at 52.6%, so a coin flip by tip), NYK 0.73 (Chicago by 6), PHX 0.69 (Clippers by 10 on the road), GSW 0.62 (Utah by 4), POR 0.56 (Minnesota by 9 even after Avdija played; closed 61%). All eight were market favorites, and none of the misses came from news we could have seen at 10 AM.
**CLV (12-01):** Bulls +15.5 -0.6, Bulls +17.5 -0.9, Raptors +22.5 -1.0, Clippers +21.5 -1.2 (average -0.9, 0 of 4 positive). All four cushions drifted slightly against us while all four won by margin. Week 7: 2 of 8 positive, average +0.11. Season: 9 of 32 positive, average -0.71.
**Leg-cost tally (season):** team `cg` 3-5 14-2, `cg` 2-3 7-0, `cg` 1-2 1-0, `cg` <1 3-0; props `cg` 3-5 2-0, `cg` 2-3 2-2, `cg` 1-2 1-0. Picked legs 30-4 against a summed fair of 27.30 (34 legs; the overconfidence test needs 60, but we are running 2.7 legs ahead of our own fair).
**Underdog/fade scorecard:** still empty.
**Line history:** +9,267 graded rows from the 12-01 snapshot (178 prop rungs void for DNPs). 63 games graded. Calibration (n / games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 2126 / 63 / 62.3 / 65.8 | 3718 / 720 / 60.9 / 65.1 |
| -250..-399 | 1780 / 63 / 73.9 / 75.8 | 2253 / 692 / 73.0 / 75.7 |
| -400..-649 | 1503 / 63 / 80.8 / 83.1 | 1757 / 661 / 80.2 / 83.2 |
| <=-650 | 1628 / 63 / 89.3 / 91.0 | 3642 / 700 / 89.8 / 92.4 |

- **Prop shades:** -150..-249 stays (-2.38 SE, ratio now 60.9/65.1); <=-650 stays (-2.61 SE, 89.8/92.4). **New:** -400..-649 props now sit -2.10 SE below implied over 661 player-games, so those legs get fair = 50% shaded + 50% (DK implied x 80.2/83.2). -250..-399 is -1.67 SE (not yet).
- **New team shade: game-total Overs.** The team families now rest on 63 distinct games, past the 60 the rule needs. Over rungs at -150..-700 hit 62.7% vs 74.8% implied (about -2.2 SE by games), and at -700..-1100 77.7% vs 89.7% (about -3.2 SE). From today every game-total Over rung gets fair = 50% shaded + 50% (DK implied x 62.7/74.8, or x 77.7/89.7 for -700 and shorter). Unders (83.7 vs 84.0 deep, 73.1 vs 70.5 mid) and dog cushions (91.7 vs 89.8 deep, 88.4 vs 84.0 mid, about +1 SE) are unshaded. Team-total Overs (64.6 vs 73.2, about -1.5 SE by games) stay a lean. Overs are 63 games of one early-season sample, so revisit at 100 games.
**What shaped the 12-02 slate**
- **The Over shade, applied:** before the shade, Charlotte-Boston Over 186.5 (DK 3.1-3.6 points cheaper) paired with the 76ers cushion was the second-best parlay on the board. After it, the Over costs 3.8% and drops out. A team-total Over (Hornets o85.5) still made the 3-leg, because team-total Overs are only a -1.5 SE lean. If it loses, treat team-total Overs as vetoed until the family reaches 2 SE either way.
- **Back-to-back dogs, bought deep:** Philadelphia (Embiid sat 3 of 4 back-to-back second nights) and Memphis are both on back-to-backs with no injury report by 10:45 ET. Instead of skipping them, I used rungs deep enough that a 3-point line move still leaves them at about 87% (PHI +23.5 at a +9.5 main line) and 82% (MEM +20.5). Track whether deep B2B-dog rungs hold; they are the cheapest legs on the board today.
- **Fifth morning DK decay:** DK cut Clippers +14.5 from -362 to -419 (`cg` +3.5 to +1.1) between 15:06 and 15:48 UTC while the other books held. Nets +24.5 lost its edge the same way (+2.2 to +0.4). The reverse happened for Memphis (+20.5 `cg` 2.0 to 3.2 after Detroit moved from -7.5 to -6.5). Always build from the second pull.
- **Slate:** $100 76ers +23.5 / Grizzlies +20.5 (P 0.781, 0.999 x payout), $50 Luka Doncic 35+ PRA / Kings +24.5 (P 0.761, 0.980), and $50 Hornets TT o85.5 / Nets +22.5 / Wendell Carter Jr. 8+ points (P 0.515, 0.976). The 3-leg was possible because 11 games gave seven usable ones without reusing a game.

## 2026-12-03 (Thu, week 7): grading 2026-12-02-nba
**Record:** parlays 2-1. #1 ($100): 76ers +23.5 ✓ (won outright by 16) and Grizzlies +20.5 ✓ (lost by 8): +$27.94. #2 ($50): Luka Doncic 35+ PRA ✓ (68) and Kings +24.5 ✓ (lost by 15): +$14.39. #3 ($50) ✗: Hornets TT o85.5 ✓ (99), Nets +22.5 ✓ (won by 8), Wendell Carter Jr. 8+ points ✗ (7 points in 35 minutes, 3 fouls). Day **-$7.67** against an expected -$2.30. Legs 6-1: team 5-0 (four dog cushions, one team-total Over), props 1-1 (Doncic ✓, guard; Carter ✗, big).
**Why the miss:** Carter played his full 35 minutes, with no foul trouble and no blowout (Orlando won by 8). He simply scored 7 against an 8+ rung that was set below his 12.3 projection. It was variance, and the price was fine (DK 5.3 points cheaper). It is still the third points-rung loss by a big this season (Okongwu, Lopez, Carter): bigs' points ladders are now 0-3 for us. **Rule from today: no points rungs on centers.** Use their rebounds or rebounds+assists instead, which hit at price in the line history.
**Pick'ems 6-5 against 7.87 expected.** Hits: DET 0.67, BOS 0.83, LAL 0.75, SAS 0.83, PHX 0.77, MIN 0.67. Misses: DEN 0.65 (Philadelphia won by 16; the market had moved to DEN -8.5), ATL 0.66 (Indiana by 8), OKC 0.80 (Brooklyn by 8 in OKC), DAL 0.53 (a coin flip), NYK 0.71 (Milwaukee by 11). All eleven were market favorites, and none of the misses traced to news available at 10 AM. The season is now 45-29 against 50.0 expected (-5.0 wins, about -1.4 SE). That's within noise, but the shortfall comes from favorites as well as coin flips, so keep watching it at the weekly review.
**CLV (12-02):** PHI +23.5 -3.8, MEM +20.5 +2.0, Doncic -6.5 (the market probability came from a ladder fit; the other books closed near -1500), SAC +24.5 -0.9, CHA TT -2.9, BKN +22.5 -2.7, Carter -3.7. Average -2.6, 1 of 7 positive: the worst CLV day so far, yet 6 of 7 legs won. Week 7: 3 of 15 positive, -1.17. Season: 10 of 39 positive, -1.06. CLV keeps saying our legs are priced at or slightly worse than the close. The profit (+$197 on an expected -$24) is still mostly the dog cushions running hot.
**Leg-cost tally (season):** team `cg` 3-5 18-2, `cg` 2-3 8-0, `cg` 1-2 1-0, `cg` <1 3-0; props `cg` 5+ 1-1, `cg` 3-5 2-0, `cg` 2-3 2-2, `cg` 1-2 1-0. Picked legs 36-5 against a summed fair of 33.22 (41 legs; 2.8 ahead of our own fair).
**Line history:** +11,786 graded rows from the 12-02 snapshot (800 prop rungs void for DNPs). 74 games are now graded. Calibration (n / games or player-games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 2500 / 74 / 62.2 / 65.8 | 4352 / 846 / 60.8 / 65.1 |
| -250..-399 | 2091 / 74 / 73.6 / 75.8 | 2665 / 813 / 72.6 / 75.7 |
| -400..-649 | 1766 / 74 / 80.5 / 83.1 | 2053 / 779 / 80.1 / 83.3 |
| <=-650 | 1909 / 74 / 88.9 / 91.0 | 4250 / 820 / 89.7 / 92.4 |

- **Prop shades kept and re-measured:** -150..-249 x 60.8/65.1 (-2.4 SE over player-games), -400..-649 x 80.1/83.3 (-2.3 SE), <=-650 x 89.7/92.4 (-2.7 SE). -250..-399 is now -2.0 SE (72.6 vs 75.7 over 813 player-games), right at the threshold. It gets the shade from the next run if it holds at 2.0+ SE.
- **By family (-150..-700):** dog spread rungs 82.0% vs 76.2% implied (74 games, +1.3 SE by games), favorites' spread rungs 59.8 vs 70.5, game-total Overs 65.0 vs 74.8 (now -1.8 SE by games, down from -2.2; **shade kept** until the 100-game revisit, ratio now 65.0/74.8), Unders 74.7 vs 75.0, team-total Overs 65.6 vs 73.3, team-total Unders 72.3 vs 73.5. Among props, threes (64.6 vs 71.2) and steals (63.0 vs 70.3) are the worst, assists (70.9 vs 69.9) and rebounds+assists (73.4 vs 74.5) the closest to price, and rebounds (67.8 vs 72.1) have slipped since week 5.
**What shaped the 12-03 slate**
- **Three games, so one parlay.** Under the section 1 rule for 2-3 games and the week-6 "no game in two parlays" rule, it's one 2-leg parlay. With two legs, the 60% team rule means both are team legs, so no prop today. Giannis Antetokounmpo's P+R 35+ (-340, DK 4.2 points cheaper than the other books, 13 of his last 15 games) was the best prop on the board, and it's recorded in the report as the 4b candidate that the leg-cost rule kept out.
- **Cleveland-Chicago has nothing cheap:** every team leg there is within 2 points of the other books (backtest cost about -3.5% or worse), and Harden is questionable. Today's only pick'em uncertainty is there.

- **The morning DK edge decayed a sixth time, and this time it cost the whole slate.** At 15:06 UTC, Wizards +22.5 (`cg` +3.6) with Jazz +22.5 cleared the floor at 0.976. By 15:44, FanDuel and Fanatics had shortened the Washington cushion (`cg` +2.5) and DK had cut Utah's payout (-468 to -491), so the best pair fell to 0.955. Re-pulls at 16:26 (0.955) and 17:07 (0.959) didn't recover it. With only one parlay allowed and nothing clearing 0.97, **the slate is pick'ems only**. When the section 1 minimum (one parlay) and the profit floor conflict, I keep the floor: a 2-leg parlay expecting -4% isn't worth posting. If the owner would rather see the best available parlay at $50 on days like this, say so in nba/notes.md.
- **On small slates, the `cg` 3-5 edge is the whole margin.** On 3-game days there's no second-best game to fall back on, so a single decay kills the slate. Track how often 2-3 game days end with no parlay.

## 2026-12-04 (Fri, week 7): grading 2026-12-03-nba
**Record:** no parlays on 12-03 (pick'ems only, after the profit floor failed). Pick'ems 3-0 against 2.14 expected: MIA 0.78 ✓ (by 4), CLE 0.57 ✓ (by 12, with Harden cleared), POR 0.79 ✓ (by 9). The pair that missed the floor at the second pull (WAS +22.5 / UTA +22.5, 0.955-0.959) would have won: Washington lost by 4, Utah by 9. That's one result, not evidence. The floor exists for the expected loss, not for any single night.
**CLV:** no legs on 12-03. Week 7 is still 3 of 15 positive at -1.17; season 10 of 39 at -1.06.
**Underdog/fade scorecard:** still empty.
**Line history:** +3,879 graded rows from the 12-03 snapshot (no void prop rungs; every listed player played). 77 games graded. Calibration (n / games or player-games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 2599 / 77 / 62.4 / 65.8 | 4594 / 889 / 60.9 / 65.1 |
| -250..-399 | 2181 / 77 / 73.8 / 75.8 | 2804 / 853 / 72.6 / 75.7 |
| -400..-649 | 1837 / 77 / 80.8 / 83.1 | 2153 / 813 / 80.3 / 83.3 |
| <=-650 | 1981 / 77 / 89.3 / 91.0 | 4471 / 862 / 89.7 / 92.4 |

- **New prop shade, as planned:** -250..-399 props held at -2.07 SE over 853 player-games, so from today they also get fair = 50% shaded + 50% (DK implied x 72.6/75.7). Every prop bucket is now shaded. Props are consistently 2.5-4 points worse than implied at every price.
- **By family (-150..-700, by games):** dog spread rungs 82.3% vs 76.1% implied (+1.3 SE), favorites' spread rungs 60.3 vs 70.6, game-total Overs 65.1 vs 74.7 (shade kept, ratio 65.1/74.7), Unders 74.6 vs 75.0, team-total Overs 66.1 vs 73.3, team-total Unders 72.6 vs 73.5. 1H moneylines 54.9 vs 71.1 (51 games, -2.5 SE): **new lean, no 1H/Q1 moneyline legs** until that family has 60+ games. Among props, threes (65.0 vs 71.2) and steals (63.1 vs 70.3) are worst; assists (70.4 vs 69.8) and rebounds+assists (73.5 vs 74.0) are at price.
**What shaped the 12-04 slate**
- **Two games, one parlay, both team legs.** The only pair on the board that clears 0.97 is a dog cushion from each game.
- **The second pull helped this time.** Between 15:05 and 15:47 UTC, DK held ATL +13.5 while the gap to the other books grew (`cg` +3.3 to +3.8), and the other books shortened DAL +20.5 (`cg` +1.2 to +2.1). The best pair went 0.971 to 0.973 and switched from DAL +19.5 to +20.5. Of seven second pulls so far, five decayed the edge and two improved it. Keep building from the last pull.
- **Empirical spread table, rebuilt from this season:** from 325 ESPN closing lines, the margin residual SD is 13.7, and dogs fail their spread by 12+ about 16-17% of the time (14% for dogs of 3 or fewer points). That supports deep dog cushions at about market+2-4 points, the same story as the line history.
- **Dallas tail accepted, and tracked:** DAL failed its spread by 13+ in 5 of 21 games (24% vs a ~17% base rate, about 1 SE). If DAL +20.5 loses to a blowout, treat Dallas cushions like LAC's: veto until the tail falls back.
- **Slate:** $50 Hawks +13.5 (-515) / Mavericks +20.5 (-490): P 0.677, 0.973 x payout. Pick'ems PHI 0.53 (coin flip, market favorite) and SAS 0.74.

## 2026-12-05 (Sat, week 7): grading 2026-12-04-nba
**Record:** parlay 1-0 ($50): Hawks +13.5 ✓ (won outright 107-98) and Mavericks +20.5 ✓ (lost by 7): **+$21.89** against an expected -$1.35. Legs 2-0, both dog cushions (team `cg` 3-5 and 2-3). Pick'ems 1-1 against 1.27 expected: SAS 0.74 ✓ (by 7), PHI 0.53 ✗ (Atlanta by 9, a near coin flip where we took the market favorite; Pinnacle closed ATL at about 48%, so no news was missed).
**Week 7 to date (6 slates):** parlays 7-1, +$109.13 against an expected -$8.60. Pick'ems 19-12 against 20.8 expected.
**CLV (12-04):** ATL +13.5 -0.1 (DK moved -515 to -610, but the sharp no-vig barely changed), DAL +20.5 -1.5. Week 7: 3 of 17 positive, average -1.13. Season: 10 of 41 positive, average -1.05. Unchanged story: the cushions win by margin, not by beating the close.
**Leg-cost tally (season):** team `cg` 3-5 19-2, `cg` 2-3 9-0, `cg` 1-2 1-0, `cg` <1 3-0; props unchanged (6-3). Picked legs 38-5 against a summed fair of 34.86 (43 legs; still short of the 60 needed for the overconfidence test, and running 3.1 legs ahead of our own fair).
**Underdog/fade scorecard:** still empty.
**Line history:** +2,539 graded rows from the 12-04 snapshot (no void prop rungs). 79 games graded. Calibration (n / games or player-games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 2666 / 79 / 62.3 / 65.8 | 4748 / 917 / 61.0 / 65.1 |
| -250..-399 | 2240 / 79 / 73.6 / 75.8 | 2888 / 882 / 72.3 / 75.7 |
| -400..-649 | 1882 / 79 / 80.5 / 83.1 | 2226 / 838 / 80.1 / 83.3 |
| <=-650 | 2031 / 79 / 89.1 / 91.0 | 4620 / 889 / 89.5 / 92.4 |

- **Prop shades re-measured and kept** (all four buckets now -2.3 to -3.2 SE over player-games): x 61.0/65.1, 72.3/75.7, 80.1/83.3, 89.5/92.4.
- **By family (-150..-700, SE by games):** dog spread rungs 82.3% vs 76.2% (+1.3), favorites' spread rungs 61.0 vs 70.6 (-1.5), game-total Overs 64.8 vs 74.8 (-2.0; shade kept, ratio 64.8/74.8), Unders 74.1 vs 75.0, team-total Overs 66.0 vs 73.3 (-1.5), team-total Unders 72.1 vs 73.5. Props: threes (65.1 vs 71.2) and steals (63.0 vs 70.2) are worst; assists (70.4 vs 69.9) and rebounds+assists (73.4 vs 74.6) are at price. Points (71.4 vs 74.6) and rebounds (68.1 vs 72.1) each sit about -2.2 to -2.5 SE.
**What shaped the 12-05 slate**
- **Two games, one parlay, both team legs**, the same structure as 12-04. Both chosen legs sit in the team `cg` 3-5 bucket (19-2 this season), and both are dog cushions, the one family that keeps beating implied (82.3 vs 76.2).
- **A sharp move against a chosen side.** Pinnacle went from MEM +3.5 to +4.5 (POR -171 to -185) between 15:05 and 16:01 UTC with no injury news. The fair was rebuilt on the new center, and +17.5 still clears, but this is the first time we've used a cushion on a side Pinnacle moved away from during the run. The stake drops to $50 (EV -1.2%). Watch its CLV: if leg CLV on sides the sharp book moved away from at publish is clearly negative over time, require no adverse Pinnacle move for cushions.
- **Star-out dogs:** Detroit without Cunningham is 4-1 SU and 4-1 ATS with big covers. The line already prices his absence (BOS -5 at DET). The ratings model, which can't separate Cade games, leans DET by 0.4. The cushion relies on the empirical dog table, not on the model.
- **Rotation check beat a stale search hit:** a web result said Memphis had ruled out Coward, Wells and Spencer against Portland. The box scores showed all three in Memphis's last three games, and they are absent from the official report, so the result was from an older season. Always verify web injury claims against the official report and recent box scores.

## 2026-12-06 (Sun, week 7): grading 2026-12-05-nba
**Record:** parlay 1-0 ($50): Grizzlies +17.5 ✓ (won 102-88 in Portland) and Pistons +19.5 ✓ (lost 117-103): **+$16.58** against an expected -$0.60. Legs 2-0, both dog cushions in the team `cg` 3-5 bucket. Pick'ems 1-1 against 1.26 expected: BOS 0.64 ✓ (by 14), POR 0.62 ✗ (Memphis by 14 after Holiday was ruled out at the late swap; the market moved further toward Portland during the day, so the miss came from the game, not from news we had missed).
**Week 7 (7 slates, complete after tonight):** parlays 8-1, +$125.71 against an expected -$9.20. Pick'ems 20-13 against 22.1 expected.
**CLV (12-05):** DET +19.5 -1.6, MEM +17.5 -1.9. The Memphis leg was the first cushion taken on a side Pinnacle had moved away from during the run, and it closed 1.9 points worse, as you'd expect. One leg isn't enough to make a rule, so keep tracking it. Week 7: 3 of 19 positive, average -1.20. Season: 10 of 43 positive, average -1.08.
**Leg-cost tally (season):** team `cg` 3-5 21-2, `cg` 2-3 9-0, `cg` 1-2 1-0, `cg` <1 3-0; props 6-3. Picked legs 40-5 against a summed fair of 36.59 (45 legs; 3.4 ahead of our own fair, and the overconfidence test needs 60).
**Underdog/fade scorecard:** still empty.
**Line history:** +2,334 graded rows from the 12-05 snapshot (77 prop rungs void for DNPs). 82 games graded. Calibration (n / games or player-games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 2736 / 81 / 62.0 / 65.8 | 4901 / 944 / 61.2 / 65.1 |
| -250..-399 | 2294 / 81 / 73.2 / 75.8 | 2953 / 906 / 72.2 / 75.7 |
| -400..-649 | 1929 / 81 / 80.5 / 83.1 | 2292 / 863 / 80.1 / 83.3 |
| <=-650 | 2083 / 81 / 89.0 / 91.0 | 4744 / 916 / 89.5 / 92.4 |

- **Prop shades re-measured and kept:** x 61.2/65.1, 72.2/75.7, 80.1/83.3, 89.5/92.4. All four buckets are 2.8-3.9 SE below implied by a game-clustered SE, and above 2 SE by the binomial-by-player-game SE used before.
- **Team buckets: still no shade.** The binomial SE by games gives -0.7 SE (-150..-249) down to -0.4 SE. A game-clustered SE, which averages the residuals of every rung in a game, gives -2.9 SE for -150..-249, which would pass. I kept the binomial-by-games method, the one used all season, so the rule doesn't change because of a method switch. Revisit at 100 games. We almost never use -150..-249 team legs anyway.
- **By family (-150..-700):** dog spread rungs 81.7% vs 76.2% (+1.2 SE by games), game-total Overs 64.5 vs 74.8 (-2.1; **shade kept, ratio 64.5/74.8**), Unders 73.9 vs 75.0, team-total Overs 65.8 vs 73.3, favorites' spread rungs 61.1 vs 70.5. 1H moneylines 54.5 vs 71.1 (55 games): the no-1H/Q1-ML lean stays. Among props, threes (65.1 vs 71.2) and steals (63.0 vs 70.3) are still the worst, and assists (70.2 vs 69.9) and rebounds+assists (73.5 vs 74.5) are at price.
**What shaped the 12-06 slate**
- **The cheapest leg changed at every pull.** At 15:05 it was PHX +17.5 and LAC +15.5..+21.5 (`cg` +3.0..+3.3). At 15:37 it was PHX +18.5 alone, and at 16:05 the Bucks-Jazz Under 247.5 alone (`cg` +0.7 -> +3.0). Pinnacle's main lines barely moved. That makes eight of nine runs where the morning `cg` edge shifted between pulls, and today it flipped three ways in an hour. When the cheap leg changes this much with no line move, the `cg` 3-5 "edge" looks like DK quote noise as much as a discount. Keep building from the last pull, and keep the stake at $50 when the edge sits on a single leg.
- **Same leg in two parlays.** Every pair clearing 0.97 at the final pull contained the Under 247.5, so both $50 parlays use it to reach the section 1 minimum of two. This goes one step past the 12-01 shared-game case (two different Bulls rungs). If the Bucks-Jazz game goes over, the day is 0-2. I've flagged it in the note. The owner can pick a single parlay instead via nba/notes.md.
- **OKC cushion veto (new team tail):** OKC has failed its spread in 9 of its last 10 games, 5 by 10+, so its +11.5..+15.5 cushions were left out even with DK 2.5-2.7 points cheap. Lift the veto when OKC's last-10 ATS failure rate falls back toward 50%.
- **No prop again:** every qualifying prop costs about 3% (Garland, Doncic, Kuzma, Jokic combos with `cg` +3.7..+4.6), and none fits under the floor next to a team leg. That's four slates in a row with no player leg, and the weekly 4b "all three groups" aim is not being met. Raise it in tomorrow's weekly review: either accept that 4b yields to leg cost, or ask the owner whether one $50 prop parlay a day is wanted for variety.
- **Slate:** $50 Under 247.5 (MIL@UTA) / Under 241.5 (LAL@OKC) (P 0.697, 0.973) and $50 Under 247.5 / Phoenix +17.5 (P 0.602, 0.972). Pick'ems are all market favorites.

## 2026-12-07 (Mon, week 8): week 7 review and grading 2026-12-06-nba
**12-06 record:** parlays 2-0. #1 ($50): Bucks-Jazz Under 247.5 ✓ (245) and Lakers-Thunder Under 241.5 ✓ (230): +$19.81. #2 ($50): Bucks-Jazz Under 247.5 ✓ and Phoenix +17.5 ✓ (lost by 11): +$30.66. Day **+$50.47** against an expected -$2.75. Legs 3-0 (distinct), all team legs. The shared leg cleared by only 2.5 points. Pick'ems 4-3 against 4.79 expected. Hits: HOU 0.78, UTA 0.58 (by 27), MIN 0.76 (by 1), DEN 0.87. Misses: CLE 0.50 (Orlando by 13), OKC 0.51 (Lakers by 4), both coin flips, and NYK 0.79 (Washington by 3 with Anunoby out; Ayton was also out, so it was variance). All seven were market favorites.
**CLV (12-06):** MIL-UTA Under 247.5 -1.45, LAL-OKC Under 241.5 -0.61, PHX +17.5 -0.84 (0 of 3 positive).
**Line history:** +8,082 graded rows from the 12-06 snapshot (175 prop rungs void for DNPs, 0 team rungs ungradable). The grader was re-checked by regrading the 12-05 snapshot: all 2,334 rows matched the stored results, stats and closing prices exactly. 88 games are now graded. legs.csv is 16.9 MB, so `legs-2.csv` starts once it passes 20 MB.

### Week 7 review (Nov 30-Dec 6; full report in nba/reports/2026-12-07-week.md)
- **Parlays 10-1, +$176.18 against an expected -$11.90.** Legs 21-1 (distinct) against a summed fair of 18.38: team 19-0 (84.4% average implied), props 2-1 (Doncic guard ✓, Davis wing ✓, Carter big ✗). All three player groups appeared, but only in the first three slates. Luck, not skill: expected profit was negative every day.
- **Stake tiers:** $100 2-0 (+$56.29), $50 8-1 (+$119.89). Season: $100 3-0, $50 17-4. No $150/$200 yet (no parlay has reached EV >= +2%).
- **Rest:** 6 legs in games with a back-to-back team, 6-0.
- **Pick'ems 24-16 against 26.81 expected.** Coin flips 7-5 this week (season 10-15 against 13.5 expected, 25 picks; the check comes at 30). 0.65+ picks are 37-13 on the season against 37.9 expected: calibrated.
- **CLV:** week -1.16 (3 of 22 positive): cushions -0.58 (16 legs), Unders -1.03, team-total Over -2.95, props -3.79. Season -1.07 (10 of 46).
- **Three-week CLV rule triggered:** props (-4.6, -0.8, -3.8) and dog cushions (-0.9, -0.2, -0.6) have closed against us three weeks running. Props are already at the minimum. Cushions are 33-2 on the season and the line history has dog spread rungs at 81.6% against 76.1% implied, so they stay, but tighter (change 1 below).
- **Leg-cost tally (season):** team `cg` 3-5 22-2, 2-3 11-0, 1-2 1-0, <1 3-0; props 6-3. Team legs 37-2 (94.9%) against 84.5% implied; props 66.7% against 79.3%. That's week 3 of the 4-week props test: props trail by far more.
- **Calibration (88 games):** prop shades re-measured and kept: x 61.8/65.3 (-150..-249), 72.7/75.8, 80.5/83.4 and 89.7/92.5 (-2.3 to -3.3 SE by player-games). Team buckets still under 2 SE by games, so no shade. Game-total Over shade kept (66.2/74.7; deep 79.9/89.6; -1.8 SE, with the revisit at 100 games). 1H/Q1 moneylines 56.0% vs 69.1% over 59 games: the lean stays, and it becomes a rule at 60 games if it still holds 2 SE.
- **Picked legs:** 43-5 against a summed fair of 38.98 (48 legs).

**What changes in week 8**
1. Dog cushions need `cg` >= +2.0 and no Pinnacle move against their side during the run.
2. Props stay at the 4b minimum: assists, R+A or P+R floors on stable starters with `cg` >= +2. No points rungs on centers, no threes ladders.
3. Same-leg reuse stays a last resort at $50 (the 12-06 shared Under came within 2.5 points of a 0-2 day).
4. Variety yields to the floor. The owner can ask in nba/notes.md for a daily $50 prop parlay at about -3% EV.

**What shaped the 12-07 slate: pick'ems only**
- **Four games, a stable board, nothing clears.** Over four fresh pulls (15:06-16:17 UTC) the best pair was Hornets +17.5 / Pelicans +17.5 at 0.966 x payout (best 3-leg 0.942). Hornets +17.5 (`cg` +3.0, EV -1.1%) was the only leg better than -2.2%. Same call as 12-03: the floor beats the slate minimum. That makes two of the last six slates parlay-free.
- **First stable board of the season:** DK's `cg` gaps barely moved in 71 minutes. The one change went against us: Pacers +13.5 went from `cg` +2.3 to +1.2 after the first pull.
- **Questionable stars shaped the vetoes:** Giannis (MIA), Coby White (CHA), Barrett (TOR) and Curry (GSW) were all questionable, which took four of eight teams out of the prop pool. Brooklyn cushions were vetoed on team tail (failed by 12+ in 6 of 21 games).
- **Pick'ems:** IND 0.54 and GSW 0.58 are coin flips taken with the market favorite. TOR 0.68 and CHI 0.59.

## 2026-12-08 (Tue, week 8): grading 2026-12-07-nba
**Record:** pick'ems only, 3-1 against 2.39 expected. IND 0.54 ✓, TOR 0.68 ✓, GSW 0.58 ✓ (by 1), CHI 0.59 ✗ (Brooklyn by 27). The Chicago miss came from news after publish: Giddey and Powell were ruled out, and Pinnacle closed CHI at 0.517. Coin flips 2-0 (season 12-15 over 27). Week 8 pick'ems 3-1. No parlays, so no CLV.
**Line history:** +4,635 rows (295 void). 92 games. Prop shades re-measured and kept: 61.5/65.3, 72.3/75.8, 80.1/83.4, 89.6/92.5 (-2.5 to -3.1 SE by player-games). Team buckets -0.5 to -0.6 SE: no shade. Game-total Over shade kept (66.6/74.8, -1.7 SE). 1H/Q1 moneylines 57.3% vs 69.2% over 60 games, only -1.9 SE, so it stays a lean and doesn't become a rule. Dog spread rungs 81.3% vs 76.2%.
**Grader check:** a rebuilt grader matched all 8,082 stored 12-06 rows by key. 54 stats differed by ESPN's later box-score correction (MIN-LAC rebounds). Normalize suffixes (Jr/Jr.) and the "LA Clippers" alias.
**What shaped the 12-08 slate**
- **Two games, and every qualifying pair ran through a Memphis cushion** (DK 3-4 points cheaper than six books; MEM failed its spread by 12+ only 1 of 24). Both parlays share the game (rungs +17.5 and +20.5), the same pattern as 12-01. $50 each.
- **First prop in five slates:** Tatum 12+ R+A (wing, `cg` +3.1, 12 of his last 15). It fits the week-8 prop rule (R+A floor, stable starter, `cg` >= +2).
- **Questionable dog starters:** Coward and Jerome (MEM) are questionable. The market should already carry that, but the CLV on these cushions will show whether taking a dog cushion before its own questionables resolve costs us. Track it alongside the 12-05 adverse-move case.

## 2026-12-10 (Thu, week 8): grading 2026-12-08-nba
**Record:** parlays 1-1, **-$32.49** against an expected -$2.05. #1 ($50) ✗: Grizzlies +17.5 ✗ (lost 109-91, missing by half a point) and Tatum 12+ R+A ✓ (13). #2 ($50) ✓: Hawks +21.5 ✓ (lost by 14) and Grizzlies +20.5 ✓: +$17.51. Legs 3-1: team 2-1, props 1-0 (Tatum, wing). Pick'ems 2-0 (BOS 0.63, SAS 0.73). No games on 12-09.
**Why the miss:** the risk flagged at publish. Jerome sat (Coward played), Pinnacle went from SAS -8.5 to about -9.5, and the +17.5 cushion closed 3.5 points worse. Like the 12-05 adverse-move leg (-1.9), a dog cushion taken before its own questionable starters resolve closed against us. **Rule from today:** no dog cushion while the dog has a questionable rotation starter, unless that player has been out long enough that the line already assumes he sits (e.g. Markkanen today). Sharing one game across both parlays cost only one parlay this time (the +20.5 rung held).
**CLV (12-08):** ATL +21.5 +0.9, MEM +20.5 -2.1, MEM +17.5 -3.5, Tatum -9.6 (the publish-time market came from a ladder fit; the other books closed near DK). Average -3.6, 1 of 4 positive. Season: 11 of 50 positive, average -1.27.
**Leg-cost tally (season):** team `cg` 3-5 23-3, `cg` 2-3 12-0, `cg` 1-2 1-0, `cg` <1 3-0; props 7-3. Picked legs 46-6 against a summed fair of 42.26 (52 legs; 3.7 ahead of our own fair).
**Week 8 to date (2 slates):** parlays 1-1, -$32.49 against an expected -$2.05. Pick'ems 5-1. Season: parlays 21-5, +$253.71 against an expected -$30.66.
**Underdog/fade scorecard:** still empty.
**Line history:** +2,758 graded rows from the 12-08 snapshot (84 prop rungs void). 94 games. The rebuilt grader matched all 4,635 stored 12-07 rows. legs.csv is 18.2 MB, so `legs-2.csv` starts next time it would pass 20 MB (about two more big slates). Calibration (n / games or player-games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 3167 / 94 / 62.2 / 65.8 | 5834 / 1116 / 61.5 / 65.1 |
| -250..-399 | 2662 / 94 / 73.6 / 75.8 | 3478 / 1075 / 72.0 / 75.7 |
| -400..-649 | 2241 / 94 / 81.2 / 83.1 | 2696 / 1023 / 80.1 / 83.3 |
| <=-650 | 2413 / 94 / 89.3 / 91.0 | 5568 / 1078 / 89.5 / 92.4 |

- **Prop shades re-measured and kept:** x 61.5/65.1, 72.0/75.7, 80.1/83.3, 89.5/92.4 (-2.6 to -3.6 SE by player-games). Team buckets -0.5 to -0.7 SE by games: no shade. Game-total Over shade kept at 65.8/74.8 (-2.0 SE by games). Dog spread rungs 80.9% vs 76.2%, Unders 73.9 vs 75.1, team-total Overs 67.0 vs 73.3, favorites' spread rungs 61.8 vs 70.5.
**What shaped the 12-10 slate**
- **The first full 2+2+3 slate since 12-02, with no game reused.** On 13 games, five had dog cushions with DK 3+ points under the other books (MIL, CHI, LAC, SAC, UTA). The 4b rule (a 3-leg can't be all team legs) and the 60% team rule together set exactly two props: Towns (big) and Booker (guard).
- **Second stable board in a row:** no `cg` decay on any chosen leg between 15:05 and 15:44, and Pinnacle didn't move against any chosen side. The one sharp move (CHI-ORL total +1) knocked out the Under 239.5 in favor of the Bulls cushion.
- **Stakes:** $100 Jazz +18.5 / Bucks +21.5 (P 0.711, EV -0.8%), $50 Bulls +19.5 / Booker 20+ P+A (P 0.716), $50 Clippers +21.5 / Kings +20.5 / Towns 12+ R+A (P 0.551). Sacramento (lost four of five by 13-19) is the leg to watch. If it loses to a blowout, add a form-based cushion veto: a dog that lost its last several games by more than the cushion's margin.

## 2026-12-11 (Fri, week 8): grading 2026-12-10-nba
**Record:** parlays **3-0, +$95.97** against an expected -$3.40. #1 ($100) ✓: Jazz +18.5 ✓ (won by 1) and Bucks +21.5 ✓ (lost by 11): +$39.56. #2 ($50) ✓: Bulls +19.5 ✓ (won by 5) and Booker 20+ P+A ✓ (26): +$18.10. #3 ($50) ✓: Clippers +21.5 ✓ (lost by 14), Kings +20.5 ✓ (won by 3) and Towns 12+ R+A ✓ (16): +$38.31. Legs 7-0: team 5-0 (all dog cushions, `cg` +3.2 to +3.7), props 2-0 (Booker guard, Towns big). Three of the five dogs won outright. Sacramento, the leg flagged as shakiest, won, so the form-based cushion veto isn't triggered.
**Luck or skill:** mostly luck again. Expected profit was -$3.40, and CLV was negative on 6 of 7 legs: Jazz -0.1, Bucks -1.9, Bulls -3.6, Booker -5.9*, Clippers +0.1, Kings -2.8, Towns -9.1* (*method artifact, see below). Average -3.3, 1 of 7 positive. Season: 12 of 57 positive, average -1.52. The cushions win because they're 80-86% legs; the closing market doesn't say DK's morning price was soft.
**CLV method fix (prop ladders):** for the third time (Tatum, Towns, Booker), the publish-time `mkt` for an Over-only ladder rung was an un-scaled ladder fit, while the close was scaled by main-line vig. That inflates the publish number by 5-9 points and makes prop CLV look far worse than it is. From today, the snapshot's `mkt` for ladder rungs must use the same main-line-vig scaling as the late swap, so the two numbers are comparable. Until then, read prop CLV as roughly flat, not -6 to -9.
**Pick'ems 6-7 against 8.21 expected,** the worst night of the season. Hits: NYK 0.63, MIA 0.53, DAL 0.52, TOR 0.71, OKC 0.60, HOU 0.77. Misses: ORL 0.73 (Chicago by 5 with Giddey back, which was known), PHI 0.64 (Detroit by 17 without Cunningham and Duren), IND 0.63 (Washington by 1), NOP 0.50 and DEN 0.50 (coin flips; Golden State by 25), LAL 0.68 (Utah by 1, Markkanen cleared after publish, Pinnacle didn't move), MIN 0.77 (Sacramento by 3). Every pick was the market favorite, and no miss came from news that broke after publish and moved the line. That's variance: SD of 13 picks at these prices is about 1.6 wins, and this was -1.3 SD.
- Coin flips 2-2 (season 14-17 over 31 against 16.7 expected, -1.0 SE): the 30-pick check shows no reason to change the market-favorite rule.
- 0.65+ picks 2-3 (season 41-16 against 43.0 expected): still calibrated.
- Week 8 pick'ems 11-8. Season 65-42 against 71.4 expected (-1.3 SE). The gap is all in the coin-flip band and on this one night.
**Underdog/fade scorecard:** still empty (no pick or leg against the market by 3+ points).
**Leg-cost tally (season):** team `cg` 3-5 28-3, `cg` 2-3 12-0, `cg` 1-2 1-0, `cg` <1 3-0; props 9-3. Picked legs 53-6 against a summed fair of 48.10 (59 legs; 4.9 ahead of our own fair). That's one leg short of the 60-leg overconfidence check in 4.0, and our fair runs **below** the actual rate (89.8% vs 81.5%), so we aren't overconfident. Don't loosen anything on that alone, because CLV says the close disagrees.
**Week 8 to date (3 slates):** parlays 4-1, +$63.48 against an expected -$5.45. Season: parlays 24-5, **+$349.68** against an expected -$34.06.
**Line history:** +15,269 graded rows from the 12-10 snapshot (169 prop rungs void for DNPs, 0 team rungs ungradable). legs.csv would have passed 20 MB, so they went into the new **`nba/history/legs-2.csv`** (same columns). The grader was rebuilt again and re-checked against the stored 12-08 rows: 2,758 of 2,758 matched by key, result, stat and close. 107 games are graded. Calibration (n / games or player-games / hit / implied):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 3607 / 107 / 61.7 / 65.8 | 6712 / 1284 / 61.3 / 65.1 |
| -250..-399 | 3027 / 107 / 73.4 / 75.8 | 4043 / 1238 / 71.9 / 75.7 |
| -400..-649 | 2550 / 107 / 80.8 / 83.1 | 3094 / 1176 / 79.9 / 83.3 |
| <=-650 | 2743 / 107 / 88.8 / 91.0 | 6404 / 1241 / 89.3 / 92.4 |

- **Prop shades re-measured and kept:** x 61.3/65.1, 71.9/75.7, 79.9/83.3, 89.3/92.4 (-2.9 to -4.2 SE by player-games). Team buckets -0.6 to -0.9 SE by games: no shade.
- Groups at -150 and shorter (n / games / hit / implied / SE): dog spread rungs 3541 / 107 / 84.8 / 83.1 / +0.5; favorites' spread rungs 378 / 71 / 60.8 / 70.8 / -1.8; game-total Overs 2003 / 107 / 70.6 / 77.9 / -1.8; Unders 2128 / 107 / 75.9 / 78.2 / -0.6; team-total Overs 1799 / 107 / 68.3 / 73.5 / -1.2; 1H/Q1 moneylines 119 / 69 / 58.0 / 68.7 / -1.9. (This cut includes every rung at -150 or shorter, so it differs a little from earlier sections' figures.) Nothing new crosses 2 SE by games. The game-total Over shade stays, the 1H/Q1 moneyline lean stays a lean, and dog cushions remain the best-calibrated team group.
**What shaped the 12-11 slate: pick'ems only**
- **One game, the NBA Cup final (Spurs vs Celtics at Hinkle Fieldhouse, neutral site),** so section 1 allows no parlays.
- **Wembanyama is questionable (left knee contusion, new after he played 35 minutes in the 12-08 semi).** DK moved SAS -155 -> -130 after the news; Pinnacle has SAS 0.548. That's a coin flip, so we take the market favorite, San Antonio. The ratings model (SAS +2.4 neutral with a healthy roster) agrees only if he plays, so the late swap should flip to Boston if he's ruled out and Pinnacle moves past 50%.

## 2026-12-12 (Sat, week 8): grading 2026-12-11-nba
**Record:** pick'ems only, **0-1** against 0.55 expected. San Antonio 0.55 ✗: Boston won the Cup final 94-84. Wembanyama played (39 min, 30 pts) and the close moved toward the Spurs (Pinnacle 0.546 -> 0.561, DK -130 -> -142), so this miss came from neither news nor price. It was a coin flip that landed on the other side. No parlays, so no CLV.
- Coin flips: season 14-18 over 32 picks against 17.3 expected (-1.2 SE). That's still inside noise, and the backtest says the 50-55% band is a true coin flip (50.2%). The market-favorite rule stays.
- Week 8 pick'ems 11-9. Season 65-43 against 72.0 expected. 0.65+ picks are still calibrated (41-16 against 43.0).
- Week 8 parlays (4 slates): 4-1, +$63.48 against an expected -$5.45. Season: parlays 24-5, +$349.68 against an expected -$34.06.
**Line history:** +1,207 graded rows from the 12-11 snapshot (0 void, 0 ungradable) went into `legs-2.csv`. The grader was rebuilt again and re-checked against the stored 12-10 rows: 15,269 of 15,269 matched by key, stat, result and close. 108 games are graded. Calibration (n / games or player-games / hit / implied / SE):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 3640 / 108 / 61.6 / 65.8 / -0.9 | 6792 / 1297 / 61.2 / 65.1 / -3.0 |
| -250..-399 | 3056 / 108 / 73.1 / 75.8 / -0.7 | 4075 / 1251 / 71.9 / 75.7 / -3.2 |
| -400..-649 | 2573 / 108 / 80.7 / 83.1 / -0.7 | 3124 / 1187 / 79.8 / 83.3 / -3.2 |
| <=-650 | 2767 / 108 / 88.7 / 91.0 / -0.8 | 6480 / 1252 / 89.2 / 92.4 / -4.3 |

- **Prop shades re-measured and kept** (x 61.2/65.1, 71.9/75.7, 79.8/83.3, 89.2/92.4). Team buckets are still under 2 SE by games, so there's no team shade.
**What shaped the 12-12 slate: pick'ems only (8 games)**
- **No DK leg was 3+ points cheaper than the other books.** Team rungs topped out at `cg` +2.0 to +2.9 (the backtest's -2.3% bucket), so the best pair was 0.958 x at 15:05 and 0.953 x at 15:35. Three of the last seven slates have now gone parlay-free on the floor. That's what the floor is for: the slates that did publish were built on `cg` 3-5 legs (28-3 this season).
- The top prop, Clingan 12+ R+A (-1.4%), lost its `cg` edge between pulls (+2.1 -> +1.9). That's the third time a prop's DK edge has decayed within an hour.
- Six of eight pick'ems are coin flips, all market favorites. The ratings model leaned against the market in two of them (WAS +2.6, GSW +3.4 at full strength), but without fresh news, as the rule requires.

## 2026-12-13 (Sun, week 8): grading 2026-12-12-nba
**Record:** pick'ems only, **5-3** against 4.66 expected. Hits: MEM 0.76 (by 33), CHA 0.50 (by 6), MIA 0.55 (by 6), MIN 0.53 (by 12), DEN 0.68 (by 14). Misses: PHI 0.56 (Orlando by 18; Pinnacle had already drifted to 0.533 at close as Orlando money came in, so the market saw some of it but still had PHI favored), CLE 0.56 (Golden State by 10 even with Green ruled out late, which helped Cleveland; variance), POR 0.52 (Atlanta by 7; closed 0.522, a pure coin flip). All eight were market favorites, and no miss came from news we had and ignored. No parlays, so no CLV.
- Coin flips 3-3 tonight; season **17-21 over 38** against about 20.5 expected (-1.1 SE). Still noise, and the backtest says the 50-55% band is 50.2%. The market-favorite rule stays.
- 0.65+ picks 2-0; season 43-16 against 44.4 expected (calibrated).
- **Week 8 is complete (Dec 7-13, 6 slates before today's):** parlays 4-1, +$63.48 against an expected -$5.45; pick'ems 16-12. The full weekly review is tomorrow's Monday run. Season: parlays 24-5, +$349.68; pick'ems 70-46 against 76.7 expected.
**Line history:** +9,399 graded rows from the 12-12 snapshot went into `legs-2.csv` (207 prop rungs void for DNPs, 0 team rungs ungradable). The grader was rebuilt again and re-checked: 1,207 of 1,207 stored 12-11 rows matched exactly; on 12-10, 15,191 of 15,269 matched and the 78 differences are all ESPN box-score stat corrections (assists reassigned, e.g. Anthony Davis P+A 22 -> 21), not grader errors. 117 games are graded. Calibration (n / games or player-games / hit / implied / SE):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 3902 / 116 / 61.3 / 65.8 / -1.0 | 7346 / 1397 / 61.1 / 65.2 / -3.2 |
| -250..-399 | 3278 / 116 / 72.5 / 75.8 / -0.8 | 4409 / 1346 / 71.7 / 75.7 / -3.4 |
| -400..-649 | 2763 / 116 / 80.3 / 83.1 / -0.8 | 3375 / 1277 / 79.4 / 83.3 / -3.7 |
| <=-650 | 2972 / 116 / 88.3 / 91.0 / -1.0 | 7011 / 1353 / 88.9 / 92.4 / -4.9 |

- **Prop shades re-measured and updated** to x 61.1/65.2, 71.7/75.7, 79.4/83.3, 88.9/92.4. Team buckets are still under 2 SE by games: no team shade. Picked legs unchanged at 53-6 (59 legs) against a summed fair of 48.10.
**What shaped the 12-13 slate (6 games, two team-leg parlays)**
- **Only three games had legs that clear the floor:** the Raptors-Thunder Under ladder (`cg` +3.0..+3.4), the Clippers dog cushions (+3.0..+3.5) and Bulls +22.5 (+2.6). Every pair that clears 0.97 uses two of those three games, so the two parlays share one leg (the Under 237.5), which is the 12-06 pattern again. The 3-leg (Under + LAC + CHI, 0.98 x) is all team legs, which 4b forbids, and no prop fits under the floor (best was LaVine at -3.2%, vetoed anyway for Keegan Murray Q).
- **Trade veto (new):** Brooklyn's cushions (+18.5..+20.5, `cg` +3.1..+3.4) were the other cheap legs, but the Nets sent Porter Jr. (their 38-minute starter) and Mann to New Orleans on 12-11. Murphy III and Poole are listed "available, trade pending". A dog whose rotation depends on a pending trade is the same risk as a questionable starter, so no cushions on BKN (and nothing from NOP either). Lift this once the new rotation has played a game.
- **Stable board for the third straight run:** between 15:06 and 15:36 no chosen leg's `cg` decayed (Clippers +21.5 went +3.0 -> +3.4), Pinnacle moved toward the Clippers (+7.5 -101 -> +101), and the TOR-OKC total held at 221. The 10:30 AM injury report had no changes from 10:00.
- **Stakes:** #1 at $100 (EV -0.8%, P 0.700, no own-team questionables on either leg). #2 at $50 (EV -2.7%, reuses the Under). If the Under fails, the day is 0-2.

## 2026-12-14 (Mon, week 9): week 8 review and grading 2026-12-13-nba
**12-13 record:** parlays **2-0, +$66.15** against an expected -$2.15. #1 ($100): Raptors-Thunder Under 237.5 ✓ (226) and Clippers +21.5 ✓ (lost by 5 in OT): +$41.81. #2 ($50): the same Under ✓ and Bulls +22.5 ✓ (won by 8): +$24.34. Legs 3-0 (distinct), all team legs. Pick'ems 4-2 against 3.99 expected: BOS 0.73 ✓, OKC 0.62 ✓, SAS 0.72 ✓, NOP 0.61 ✓; misses DET 0.53 (the late-swap coin flip after Haliburton was ruled out; Indiana won by 14) and HOU 0.78 (Chicago by 8; the close moved further toward Houston, Pinnacle -375, so a plain upset).
**CLV (12-13):** Under 237.5 -1.2, Bulls +22.5 -0.1, Clippers +21.5 -5.0 (Wembanyama played and Pinnacle went from SAS -7.5 to about -9.5). 0 of 3 positive.
**Line history:** +6,172 graded rows from the 12-13 snapshot went into `legs-2.csv` (474 prop rungs void for DNPs, 0 team rungs ungradable). The rebuilt grader matched 9,351 of 9,399 stored 12-12 rows; the 48 differences are ESPN stat corrections (e.g. Giannis P+R 39 -> 40). 122 games are graded.

### Week 8 review (Dec 7-13; full report in nba/reports/2026-12-14-week.md)
- **Parlays 6-1, +$129.63 against an expected -$7.60.** Legs 13-1 (distinct) against a summed fair of 11.6: team 10-1 (83.0% average implied), props 3-0 (Booker guard, Tatum wing, Towns big, all R+A/P+A floors). The one loss was the Memphis +17.5 cushion taken while Jerome was questionable (which led to the 12-08 rule). Luck, not skill: expected profit was negative every day.
- **Stake tiers:** $100 2-0 (+$81.37), $50 4-1 (+$48.26). Season: $100 5-0 (+$197.96), $50 21-5 (+$217.88). Still nothing at $150/$200.
- **Rest:** no picked leg was in a game with a team on the second night of a back-to-back.
- **Pick'ems 20-14 against 21.16 expected.** Coin flips 6-7 this week; season 17-22 over 39. 0.65+ picks season 45-17 against 46.1 expected (calibrated). Market-favorite rule stays.
- **CLV:** week -3.12 (2 of 14 positive); team legs -1.73, dog cushions -1.79 (10 legs), props about -8 (method artifact). Season -1.55 (12 of 60).
- **Four-week props test is done:** season team legs 47-3 (94.0%) against 84.1% implied; props 9-3 (75.0%) against 80.9%. Props trail, so **props are now formally at the 4b minimum** (only where a 3-leg needs one and still clears 0.97).
- **Dog cushions: four straight weeks of negative CLV** (-0.9, -0.2, -0.6, -1.8). They stay because results (43-3) and the line history (dog spread rungs 84.3% vs 83.0% implied over 122 games) both say they're fairly priced or better, but the two biggest adverse closes both came from questionables resolving, so check both teams' questionables, not just the dog's.
- **Calibration (122 games):** prop shades updated to x 61.1/65.2, 72.0/75.7, 79.5/83.3, 88.9/92.5 (-3.3 to -5.1 SE). Team buckets still under 2 SE. **1H moneylines now cross the rule** (75 games, 57.3% vs 70.5% implied, -2.5 SE): their fair is shaded x 57.3/70.5 from today. Picked legs 56-6 against a summed fair of 50.57 (62 legs): our fair runs below the actual rate, so not overconfident, but negative CLV keeps us from loosening anything.

**What shaped the 12-14 slate (11 games, two 2-leg team parlays)**
- **Pinnacle posted nothing for any game by 11 AM ET**, so every market baseline is the de-vigged `cs` median (5-8 books for mains, 2-5 for alt ladders). That makes the deep alt-total rungs thinly priced: say so, and weight the cushion/team-tail checks more.
- **Vetoes:** Washington cushions (Kyshawn George, a 33-38 minute starter, is questionable) and Milwaukee cushions (Kuzma questionable), the two cheapest dog groups on the board. Minnesota-Utah Unders lost their DK edge between pulls (`cg` +3.9 -> +2.6 at 240.5, DK moved -435 -> -447): the fourth time a `cg` edge decayed within an hour, so it was dropped. Brooklyn cushions were passed on team tail (lost by 12+ against the spread in 6 of 24, double the modeled rate), not on the trade.
- **Seven teams are on the second night of a back-to-back** (BKN, DET, TOR, BOS, CHI, HOU, NOP). Props on all of them were vetoed under the rest rule (each has rested a starter in that spot). Toronto's back-to-back helps the Raptors-Hornets Under.
- **No prop fit:** the best qualifying prop (Bane 15+ points, `cg` +4.9) priced at -4.0%, which takes any parlay under 0.97. The 3-leg (which 4b says must include a player leg) was dropped, as the rules allow.
- **Edge decay struck at the final pull, again:** the Celtics-Wizards Under 232.5 (planned for a $100 parlay) went `cg` +3.3 -> +1.9 between 16:05 and 16:32 UTC as FanDuel and Hard Rock moved toward the Over. That's the fifth decay this season and the second today. The final re-pull of every chosen leg is the step that catches these; keep it.
- **Stakes:** both $50. #1 Bulls +19.5 + Grizzlies +17.5 (P 0.720, EV -2.8%); #2 Raptors-Hornets Under 224.5 + Grizzlies +17.5 (P 0.685, EV -2.9%). With only three usable games, the two parlays share Memphis (best tail in the league, no questionables), so a Warriors blowout makes the day 0-2.

## 2026-12-15 (Tue, week 9): grading 2026-12-14-nba
**Record:** parlays **2-0, +$38.40** against an expected -$2.85. #1 ($50): Bulls +19.5 ✓ (lost by 5) and Grizzlies +17.5 ✓ (won by 6): +$17.50. #2 ($50): Raptors-Hornets Under 224.5 ✓ (209) and the same Grizzlies +17.5 ✓: +$20.90. Legs 3-0 (distinct), all team legs (two dog cushions, one alt-total Under). The shared Memphis leg was the known risk; it held. Week 9 to date: parlays 2-0, +$38.40. Season: parlays 28-5, +$454.23 against an expected -$39.06.
**Pick'ems 6-5 against 6.97 expected.** Hits: BOS 0.77, MIA 0.72, DAL 0.71, PHX 0.52, MIN 0.64, LAL 0.70. Misses:
- DET 0.73 (Brooklyn by 2): Duren was downgraded to out after publish on top of Cunningham, but Pinnacle still closed DET 74%. Variance.
- HOU 0.62 (New York by 6): VanVleet was ruled out and Sengun (questionable at the late swap) didn't play. The close fell from 61.5% to 55.3%, so the market saw most of it. That's late news, not a model miss. It's the kind of game the late swap could flip only if the favorite drops below 50%.
- TOR 0.52, PHI 0.53, GSW 0.51: three coin flips, all market favorites, all lost (Orlando by 32 even without Banchero and Wagner).
- Coin flips: 1-3 tonight; season **18-25 over 43**, against about 22.8 expected (-1.5 SE). It's still inside noise, and the backtest's 50-55% band is a true 50.2% over 502 games, so the market-favorite rule stays. Watch it: if it reaches -2 SE by the next weekly review, break the coin flips down by home/away and by rest.
- 0.65+ picks 4-1 tonight; season 49-18 against about 49.7 expected (calibrated). Season pick'ems 80-53.
**CLV (12-14):** Under 224.5 -0.2, Bulls +19.5 -2.3 (Pinnacle moved toward Miami once Giannis was cleared), Grizzlies +17.5 +0.7. Average -0.6, 1 of 3 positive. Season -1.50 over 63 legs (13 positive). Dog cushions are still closing slightly against us while hitting (46-3).
**Underdog/fade scorecard:** still empty. No pick'em or moneyline leg differed from Pinnacle by more than 3 points.
**Line history:** +12,093 graded rows from the 12-14 snapshot went into `legs-2.csv` (394 prop rungs void for DNPs, 0 rows ungradable). The grader was rebuilt again and re-checked against the stored 12-13 rows: 5,141 of 5,141 matched by key, stat, result and close. The rebuilt grader first missed the Clippers game because ESPN names them "LA Clippers", so an alias was added. 133 games are graded. Calibration (n / games or player-games / hit / implied / SE):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 4472 / 133 / 62.1 / 65.7 / -0.9 | 8413 / 1592 / 61.0 / 65.2 / -3.4 |
| -250..-399 | 3756 / 133 / 73.7 / 75.8 / -0.5 | 5018 / 1533 / 71.5 / 75.7 / -3.6 |
| -400..-649 | 3176 / 133 / 81.4 / 83.1 / -0.5 | 3867 / 1454 / 79.1 / 83.3 / -3.9 |
| <=-650 | 3396 / 133 / 88.7 / 91.0 / -0.8 | 7968 / 1541 / 88.7 / 92.5 / -4.6 |

- **Prop shades updated** to x 61.0/65.2, 71.5/75.7, 79.1/83.3, 88.7/92.5. The team buckets are still under 2 SE by games, so there's no team shade.
- Groups at -150 and shorter (n / games / hit / implied / SE): dog spread rungs 4438 / 133 / 84.0 / 83.0 / +0.3; favorites' spread rungs 432 / 85 / 62.5 / 70.4 / -1.5; game-total Overs 2487 / 133 / 73.0 / 77.9 / -1.3; Unders 2647 / 133 / 75.1 / 78.3 / -0.8; team-total Overs 2232 / 133 / 69.6 / 73.5 / -1.0; 1H moneylines 81 / 81 / 59.3 / 70.2 / -2.0 (the shade stays, x 59.3/70.2).
- Picked legs **59-6** (65 legs) against a summed fair of 53.04: our fair still runs below the actual rate (not overconfident).
**What shaped the 12-15 slate: pick'ems only (2 games)**
- **Nothing clears the floor.** Best pair: CLE +15.5 (`cg` +3.0) with POR +9.5 at 0.959, then with the DEN@POR Under 249.5 at 0.956. Portland's cushions would also fail the questionable-starter veto (Camara Q, Lillard doubtful). No prop prices above about 0.96 under the line-history shades.
- **No edge decay this time:** between 15:05 and 15:50 the CLE +15.5 edge grew (`cg` +2.3 -> +3.0) and Pinnacle firmed both favorites by about 0.2 points.
- **Pick'ems:** SAS 0.65 (market 63.3%; the ratings like SAS more but don't know Fox is out), DEN 0.54 (coin flip, market favorite).

## 2026-12-16 (Wed, week 9): grading 2026-12-15-nba
**Record:** pick'ems only, **2-0** against 1.19 expected. SAS 0.65 ✓ (117-113 at CLE, with Fox, K. Johnson, Harper and Kornet out), DEN 0.54 ✓ (120-111 at POR). No parlays, so no profit or CLV. Week 9 to date: parlays 2-0, +$38.40 (expected -$2.85); pick'ems 8-5. Season: parlays 28-5, +$454.23 against an expected -$39.06; pick'ems 82-53.
- Coin flips: 1-0 tonight (DEN); season **19-25 over 44** (about -1.4 SE). The market-favorite rule stays; the next weekly review does the home/away and rest breakdown if it reaches -2 SE.
- 0.65+ picks: 1-0 tonight (SAS); season 50-18.
**Underdog/fade scorecard:** still empty.
**Line history:** +2,364 graded rows from the 12-15 snapshot went into `legs-2.csv` (77 prop rungs void for DNPs, 0 ungradable). The grader was rebuilt and re-checked against the stored 12-14 rows: all 12,093 keys matched, and 36 differ only by ESPN stat corrections. 135 games are graded. Calibration (n / games or player-games / hit / implied; SE by games as before):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 4537 / 135 / 62.4 / 65.7 / -0.8 | 8566 / 1617 / 61.0 / 65.2 / -3.5 |
| -250..-399 | 3814 / 135 / 74.1 / 75.8 / -0.5 | 5092 / 1554 / 71.6 / 75.7 / -3.6 |
| -400..-649 | 3223 / 135 / 81.6 / 83.1 / -0.4 | 3932 / 1475 / 79.1 / 83.3 / -4.1 |
| <=-650 | 3445 / 135 / 88.8 / 91.0 / -0.8 | 8104 / 1565 / 88.8 / 92.5 / -4.6 |

- **Prop shades updated** to x 61.0/65.2, 71.6/75.7, 79.1/83.3, 88.8/92.5. The team buckets are still under 2 SE by games, so there's no team shade.
- **Method note:** a game-clustered SE (summing residuals within each game) puts the team -150..-249 bucket at -3.2 SE, against -0.8 by the per-game binomial used so far. Rungs inside one game are strongly correlated, so the binomial-by-games figure stays the rule. If the clustered figure is still past -3 at the next weekly review, consider a small team shade in that bucket.
- Groups at -150 and shorter (n / games / hit / implied): dog spread rungs 4510 / 135 / 84.1 / 83.0; favorites' spread rungs 434 / 86 / 62.7 / 70.4; game-total Overs 2524 / 135 / 73.4 / 77.8; Unders 2687 / 135 / 75.4 / 78.3; team-total Overs 2265 / 135 / 69.9 / 73.5; 1H moneylines 82 / 82 / 59.8 / 70.1 (the shade stays at x 59.8/70.1).
- Picked legs: 59-6 (65 legs) against a summed fair of 53.04. That's unchanged, and still not overconfident.

**What shaped the 12-16 slate (13 games, three $50 parlays)**
- **Pinnacle posted every game**, which gave a sharp main-line anchor for the first time in a week. The deep cushion rungs still use the `cs` median (2-6 books).
- **Only two non-vetoed games clear the floor: Phoenix and New Orleans cushions** (`cg` +3.0..+3.8). Every parlay uses at least one of them, and NOP is in all three. A Knicks win by 20+ makes the day 0-3 (-$150). That's the 12-06/12-14 shared-leg pattern on a bigger scale. If NOP fails, consider capping the slate at two parlays when every parlay shares one game.
- **Vetoes:**
  - **Bucks +27.5** (the best price on the board, EV -0.2%): Ament (questionable) started 12-14, so the 12-08 questionable-starter rule applies. Milwaukee has also lost its last four by 11-33. This is the first use of a form check: a dog that lost two of its last four by more than the cushion's margin.
  - **Wizards +22.5:** Sarr Q, and Washington lost the same matchup by 31 on Monday.
  - **OKC -7.5:** a favorite rung, and Hartenstein is Q.
- **Prop:** Lendeborg 6+ rebounds (wing, `cg` +3.9, 7+ in 14 of his last 15). He's the only prop with an edge that also clears whether his team's questionable starter (Green) plays or not. **Edge decay hit two props between pulls:** Lendeborg `cg` +4.5 -> +3.9 (kept) and Giannis 20+ +6.0 -> +2.8 (dropped). That's six decays this season, now including props, so the second full pull stays mandatory.
- **Pick'ems:** all 13 are market favorites. The three coin flips (TOR 0.52, CHI 0.50, MIA 0.55) go to the market favorite even where the ratings lean the other way (SAS on a back-to-back, MEM).

## 2026-12-17 (Thu, week 9): grading 2026-12-16-nba
**Record:** parlays **1-2, -$79.00** against an expected -$3.25. #1 ($50): Suns +15.5 ✓ (won by 12) and Pelicans +19.5 ✓ (lost by 1): +$21.00. #2 ($50): Lendeborg 6+ reb ✗ (5) and Pelicans +18.5 ✓: -$50. #3 ($50): all three: -$50. Legs: team 3-0 (distinct), props 0-1. It was the first losing day since week 6, and one prop leg sank two parlays. Week 9 to date: parlays 3-2, -$40.60 (expected -$6.10). Season: parlays **29-7, +$375.23** against an expected -$42.31.
- **Why Lendeborg lost:** he played 29 minutes (normal), but Green (questionable) played 25 and Bassey started and took 6 boards, and Golden State lost by 23. The "clears whether Green plays or not" projection was right on minutes and wrong on share. Partly foreseeable: a rebound rung for a forward who shares the glass with two other bigs on a team that's a 7-8 point dog.
- **Props, season:** 9-4 (distinct legs, 69%) against about 80% implied. Team legs: 53-3. **New rule:** the 3-leg's required player leg may not be shared with a 2-leg. When the only qualifying prop would sit in two of three parlays, drop the 3-leg instead (a single prop miss should cost at most one parlay).
**Pick'ems 10-3** against 8.31 expected. Misses: ORL 0.63 (Cleveland by 18 on its back-to-back), DET 0.64 (Phoenix by 12), MIA 0.55 (coin flip). Coin flips 3-1 tonight (SAS, CHI and the late-swap LAL flip won); season **22-26 over 48** (about -0.9 SE now). 0.65+ picks 4-0; season 54-18. Season pick'ems 92-56; week 9 18-8.
**CLV (12-16):** Suns +15.5 -0.6, Pelicans +19.5 -0.3, Pelicans +18.5 -0.5, Lendeborg -3.2. 0 of 4 positive, average -1.15. Season about -1.48 over 67 legs (13 positive).
**Underdog/fade scorecard:** still empty.
**Line history:** +14,274 graded rows from the 12-16 snapshot went into `legs-2.csv` (595 prop rungs void for DNPs, 0 ungradable). The grader was rebuilt and re-checked: all 2,364 stored 12-15 rows matched exactly. 148 games are graded. Calibration (n / games or player-games / hit / implied / SE by games):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 4974 / 148 / 62.4 / 65.7 / -0.9 | 9397 / 1771 / 60.8 / 65.2 / -3.9 |
| -250..-399 | 4181 / 148 / 74.2 / 75.8 / -0.5 | 5574 / 1699 / 71.3 / 75.7 / -4.1 |
| -400..-649 | 3526 / 148 / 81.5 / 83.1 / -0.5 | 4319 / 1620 / 79.0 / 83.3 / -4.6 |
| <=-650 | 3775 / 148 / 88.8 / 91.0 / -0.9 | 8861 / 1712 / 88.5 / 92.5 / -6.1 |

- **Prop shades updated** to x 60.8/65.2, 71.3/75.7, 79.0/83.3, 88.5/92.5. Team buckets are still under 2 SE by games: no team shade.
- Groups at -150 and shorter (n / games / hit / implied): dog spread rungs 4948 / 148 / 83.5 / 83.0 (the edge over implied has shrunk from +1.1 to +0.5 in two nights); favorites' spread rungs 471 / 94 / 63.3 / 70.5; game-total Overs 2768 / 148 / 74.1 / 77.9; Unders 2944 / 148 / 75.1 / 78.3; team-total Overs 2484 / 148 / 70.8 / 73.5; 1H moneylines 87 / 87 / 60.9 / 70.4 (shade now x 60.9/70.4).
- Picked legs **62-7** (69 legs) against a summed fair of 56.29: still not overconfident.

**What shaped the 12-17 slate: pick'ems only (3 games)**
- **Nothing clears the floor.** The best pair is 0.960 (DAL +15.5 `cg` +3.4 with the POR@IND Under 240.5), 0.942 without Dallas, and the best 3-leg is 0.930. The Dallas cushions would also fail the questionable-starter rule: Irving left 12-16 with knee soreness, Dallas hadn't submitted its report by 10:45 AM ET, it's on a back-to-back, and Philadelphia may get Jaylen Brown back (Pinnacle moved PHI 72.0% -> 72.7% between pulls).
- **Indiana is also on a back-to-back with Haliburton unlisted** after leaving 12-16 with leg soreness, so no IND legs or props.
- **Pick'ems:** PHI 0.70, POR 0.53 (coin flip, market favorite; the ratings prefer Indiana), DEN 0.61. All market favorites.

## 2026-12-18 (Fri, week 9): grading 2026-12-17-nba
**Record:** pick'ems only, **2-1** against 1.84 expected. PHI 0.70 ✓ (111-108 over Dallas), POR 0.53 ✓ (108-100 at Indiana), DEN 0.61 ✗ (Atlanta won 122-115 at Denver). No parlays, so no profit or CLV. Week 9 to date: parlays 3-2, -$40.60 (expected -$6.10); pick'ems 20-9. Season: parlays 29-7, +$375.23 against an expected -$42.31; pick'ems 94-57.
- **Why DEN missed:** Denver's trade (Hachimura, Jones Jr. and Dunn out, trade pending) broke after publish, but Pinnacle closed DEN 61.6% against 61.8% at publish, so the market barely moved. Atlanta won without Jalen Johnson and McCollum. Mostly variance.
- Coin flips: 1-0 (POR); season **23-26 over 49** (about -0.7 SE). 0.65+ picks 1-0 (PHI); season 55-18.
**Underdog/fade scorecard:** still empty.
**Line history:** +3,477 graded rows from the 12-17 snapshot went into `legs-2.csv` (0 prop rungs void, 0 ungradable). The grader was rebuilt and re-checked against the stored 12-16 rows: all 14,274 keys matched on stat, result and close, and it reproduced the same 595 voids. 151 games are graded. Calibration (n / games or player-games / hit / implied / SE by games):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 5075 / 151 / 62.4 / 65.7 / -0.9 | 9603 / 1809 / 60.8 / 65.2 / -3.9 |
| -250..-399 | 4269 / 151 / 74.4 / 75.8 / -0.4 | 5705 / 1734 / 71.2 / 75.7 / -4.3 |
| -400..-649 | 3596 / 151 / 81.6 / 83.1 / -0.5 | 4416 / 1654 / 79.1 / 83.3 / -4.5 |
| <=-650 | 3850 / 151 / 89.0 / 91.0 / -0.9 | 9059 / 1749 / 88.5 / 92.5 / -6.4 |

- Prop shades: x 60.8/65.2, 71.2/75.7, 79.1/83.3, 88.5/92.5. Team buckets are still under 2 SE by games, so there's no team shade.
- Groups at -150 and shorter (n / games / hit / implied): dog spread rungs 5054 / 151 / 83.7 / 83.0; favorites' spread rungs 477 / 96 / 62.9 / 70.5; game-total Overs 2823 / 151 / 73.9 / 77.8 (shade now x 73.9/77.8); Unders 3004 / 151 / 75.6 / 78.3; team-total Overs 2536 / 151 / 70.7 / 73.5; 1H moneylines 89 / 89 / 61.8 / 70.3 (shade now x 61.8/70.3).
- **Dog cushions with `cg` >= 3 (91 graded rungs):** they hit 92.3%. DK's price moved 0.8 points against us by the close on average, and only 35% of them shortened. That's consistent with the slightly negative CLV on cushions: the morning DK discount is partly stale, but the legs keep cashing.

**What shaped the 12-18 slate (12 games, three parlays: $100 / $50 / $50)**
- **No back-to-backs.** Every team tonight played on 12-16 (ET), so all 24 have one day of rest. The B2B rest rule vetoed nothing.
- **Pinnacle posted every game, plus main player-points lines.** Deep cushion rungs still use the `cs` median (2-6 books).
- **Four cheap dog groups cleared every check: Memphis, Brooklyn, Sacramento and Washington** (`cg` +3.4..+4.0). Between pulls Memphis got cheaper (`cg` +3.2 -> +4.0 at +14.5), and Pinnacle moved slightly toward Memphis, Brooklyn and Washington, so no edge decayed this time.
- **Vetoes:** LAL@MIN (Doncic, Hyland, Kuminga and Shannon questionable), GSW@TOR (Curry and Green questionable; Battle and Murray-Boyles too), PHX@MIL (Herro questionable, Ament doubtful, Kennard questionable), and CLE@DET team legs (a pick'em with Joe questionable and two doubtful Pistons). Boston's -6.5 favorite rung was cheap at DK, but Pritchard and Scheierman are questionable, and favorites' rungs trail implied by 7.6 points in the line history.
- **Brooklyn's tail, accepted and tracked:** the Nets have failed the spread by 12+ in 6 of 26 games (23% vs the league's 17.7%, under 1 SE). They're ATS-positive in 6 of their last 8, and Orlando is without Banchero and Franz Wagner. Demin (bench, ~20 minutes) went questionable (illness) on the 10:30 report, and Pinnacle still moved toward Brooklyn afterwards. If BKN +17.5 loses to a blowout, reinstate the Brooklyn tail veto.
- **Washington's tail:** 6 of 28 failed by 12+ overall, and 4 of 13 as a 6+ point dog. That's why its leg sits in the $50 parlay, not the $100 one.
- **The 4b player leg, and the shared game:** Mitchell 20+ points (`cg` +2.2, 8 books; 20+ in 14 of his last 15) is the only prop that clears the floor and the 2-leg target, and only with a Memphis cushion (x 0.973 with +19.5). Memphis therefore sits in #1 (+14.5) and #3 (+19.5). A Houston win by 20+ costs both, about a 12% chance by the model. Memphis has the league's best tail (1 of 29 failed by 12+). No fifth game had a team leg above the floor, so the 3-leg was dropped and the prop sits in only one parlay (the 12-17 rule).

## 2026-12-19 (Sat, week 9): grading 2026-12-18-nba
**Record:** parlays **1-2, -$124.30** against an expected -$2.35. #1 ($100): Memphis +14.5 ✗ (Houston won 131-104, a 27-point loss) and Brooklyn +17.5 ✓ (lost by 4): -$100. #2 ($50): Sacramento +19.5 ✓ (won by 11) and Washington +17.5 ✓ (won by 3, even with Davis ruled out late): +$25.70. #3 ($50): Memphis +19.5 ✗ and Mitchell 20+ ✓ (26): -$50. Legs: team 3-2 (distinct legs; Memphis 0-2), props 1-0. Week 9 to date: parlays **4-4, -$164.90** (expected -$8.45). Season: parlays **30-9, +$250.93** against an expected -$44.66.
- **Why Memphis lost:** Houston (Adams out late) led wire to wire. Memphis had the league's best blowout tail (1 of 29 failed by 12+), and the model put a 20+ Houston win at about 12%. That's mostly variance, but **the structure turned one 12% event into two losses (-$150)**. A shared game sat in two or more parlays on 12-06, 12-14, 12-16 and 12-18; this was the first time it cost both.
- **New rule (from today):** a game may appear in at most one parlay per slate. If the floor-clearing legs all come from the same one or two games, publish fewer parlays rather than reuse a game. This narrows the 12-17 rule (no shared player leg) to the game level.
- **Washington +17.5 survived a -7.6 point CLV hit** (Davis ruled out at 6:07 PM ET). It's a reminder that the late swap couldn't find a replacement at the floor, and that CLV, not the result, is the honest grade on that leg.
**Pick'ems 6-6** against 7.99 expected (about -1.3 SE). Misses: OKC 0.60 (Charlotte won by 12), GSW 0.59 (the late flip; lost by 3 at Toronto), NYK 0.67 (lost by 3 at Washington even after Davis was ruled out), SAS 0.81 (Chicago won outright as an 82% dog), MIN 0.56 (coin flip, after Doncic was cleared) and NOP 0.72 (Sacramento by 11). Five of six misses were road/home favorites of 0.56-0.81 losing close games or to rested dogs; none was foreseeable from news we had. Season pick'ems **100-63** (expected 106.8, from picks.json confs). By band: 0.50-0.58 **25-27** (exp 27.9), 0.59-0.64 **17-14** (exp 19.1), 0.65+ **58-22** (exp 59.9). The 0.59-0.64 band is running 2 wins light over 31 picks (under 1 SE); keep watching.
**CLV (12-18):** Brooklyn +17.5 -1.2, Washington +17.5 -7.6, Mitchell 20+ -2.8, Memphis +14.5 -2.7, Sacramento +19.5 0.0, Memphis +19.5 -2.5. 0 of 6 positive, average -2.8. Season about **-1.59 over 73 legs (13 positive)**. Week 9: about -1.78 over 13 legs (1 positive). The cushions keep closing against the morning DK discount; it's the hit rate (line history below) that has carried them.
**Underdog/fade scorecard:** still empty (no pick'em differed from Pinnacle by more than 3 points).
**Line history:** +13,744 graded rows from the 12-18 snapshot went into `legs-2.csv` (826 prop rungs void for DNPs, 0 ungradable). The grader was rebuilt and re-checked against the stored 12-17 rows: all 3,477 keys matched on stat, result and close. 163 games are graded. Calibration (n / games or player-games / hit / implied / SE by games):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 5471 / 163 / 62.9 / 65.7 / -0.8 | 10429 / 1960 / 61.0 / 65.2 / -3.9 |
| -250..-399 | 4611 / 163 / 74.6 / 75.8 / -0.4 | 6164 / 1874 / 71.5 / 75.7 / -4.2 |
| -400..-649 | 3887 / 163 / 81.8 / 83.1 / -0.5 | 4772 / 1796 / 79.2 / 83.3 / -4.6 |
| <=-650 | 4152 / 163 / 89.0 / 91.0 / -0.9 | 9783 / 1896 / 88.6 / 92.5 / -6.4 |

- Prop shades updated to x 61.0/65.2, 71.5/75.7, 79.2/83.3, 88.6/92.5. Team buckets are still under 2 SE by games: no team shade.
- Groups at -150 and shorter (n / games / hit / implied): dog spread rungs 5452 / 163 / 83.7 / 83.0; favorites' spread rungs 520 / 105 / 62.3 / 70.5; game-total Overs 3048 / 163 / 75.1 / 77.9 (shade now x 75.1/77.9); Unders 3242 / 163 / 75.3 / 78.3; team-total Overs 2731 / 163 / 71.4 / 73.5; 1H moneylines 96 / 96 / 62.5 / 70.4 (shade now x 62.5/70.4).
- **Dog alt-spread rungs at DK -250..-399:** 983 rungs / 163 games hit 78.8% against 75.9% implied (cg >= 2.5: 84.2% vs 75.9% over 31 games). At -400..-649: 84.6% vs 83.4% (cg >= 2.5: 89.0% vs 83.2%, 33 games). The cushion family still beats its price; the losses come from concentration, not the leg type.
- Picked legs with a stored fair: **65-9** (74 legs) against a summed fair of 61.11. Still not overconfident.

**What shaped the 12-19 slate (4 games, one $50 parlay)**
- **All four candidate teams were on the second night of a back-to-back** (Charlotte, Orlando, Chicago and the Lakers all played 12-18), and none had filed an injury report by the 1:00 PM ET report. None of the four has rested a rotation player on a back-to-back this season, so the B2B rest rule vetoed nothing, but the run waited until 18:08 UTC for the reports. They never came.
- **The new one-game-per-parlay rule capped the slate at one parlay.** Floor-clearing team legs came from only three games (Orlando, Chicago, Lakers cushions, all `cg` +3.0..+4.4). Charlotte's +20.5/+21.5 lost their DK edge between pulls (`cg` +2.7 -> +1.8, EV -3.3%), so no fourth game paired.
- **Lakers +12.5 dropped on unexplained movement.** Pinnacle went DEN -192 -> -211 (64.1% -> 66.0%) between 15:06 and 18:08 with no public news, while DK's Lakers +12.5 drifted -277 -> -258 (`cg` +4.4). Doncic (calf, questionable on 12-18, 37 minutes last night) is the likely reason, so this is the 3b rule: find the reason before taking a side the market is leaving. Track whether the Lakers cover; if they do, the movement was noise.
- **Sensitivity check:** pickcenter-based empirical cover rates for 3.5-8.5 point dogs (212 team-games) put the cushions about 2 points below our fair (71% at 7.5 beyond the spread, 82% at 12.5 beyond). The DK line history (163 games) says dog rungs beat their price, so the fair holds. At the empirical rates the parlay would be about 0.96, below the floor. Watch whether the cushions' edge is real or a sample artifact.
- **4b:** no player leg cleared the floor with a cushion from another game. The near-misses were vetoed: Tre Jones 8+ (bench, about 19 minutes), Holiday (questionable) and Hachimura (trade pending).
- **Pick'ems:** all four are market favorites at 0.62-0.67 (POR, ATL, DAL, DEN). There are no coin flips.

## 2026-12-20 (Sun, week 9): grading 2026-12-19-nba
**Record:** parlay **0-1, -$50.00** against an expected -$0.50. #1 ($50): Orlando +12.5 ✓ (lost 99-91, by 8) and Chicago +18.5 ✗ (Dallas won 128-107, by 21). Legs: team 1-1, props none. Week 9 to date: parlays **4-5, -$214.90** (expected -$8.95). Season: parlays **30-10, +$200.93** against an expected -$45.16.
- **Why Chicago lost:** the Bulls were on the second night of a back-to-back (their report was never filed before publish), and a depleted Dallas blew them out. The model gave a 19+ point Dallas win about 16%. It's variance, but both dog cushions on the 12-19 slate came from teams on a back-to-back, and this one lost. **New check:** a dog cushion on the second night of a back-to-back needs `cg` >= 3.5 *and* a filed report, or it goes in a $50 parlay only. Track it.
- **The dropped Lakers leg would have won:** the Lakers won 114-106 at Denver. Pinnacle's unexplained move toward Denver (64.1% -> 66.0%) was noise this time. That's one case either way, so the 3b rule stands: find the reason before using a side the market is leaving.
**Pick'ems 3-1** against 2.58 expected: POR 0.63 ✓, ATL 0.62 ✓, DAL 0.67 ✓, DEN 0.66 ✗ (see above). Season **103-64** (expected 109.4). By band: 0.50-0.58 **25-27**, 0.59-0.64 **19-14** (exp 21.0), 0.65+ **59-23** (exp 61.2).
**CLV (12-19):** Orlando +12.5 **+0.9** (Pinnacle closed 73.9% vs 73.0% at publish), Chicago +18.5 **-0.8**. Week 9: about -1.53 over 15 legs (2 positive). Season about **-1.55 over 75 legs (14 positive)**.
**Underdog/fade scorecard:** still empty.
**Line history:** +4,376 graded rows from the 12-19 snapshot went into `legs-2.csv` (240 prop rungs void for DNPs, 0 ungradable). The grader was rebuilt and re-checked against the stored 12-18 rows: 12,570 keys matched, with results equal except 83 rebound-combo rungs from LAL@MIN, where ESPN has since corrected a box score (e.g. Doncic P+R 49 -> 50). Miami's 12-18 game was missing from the ESPN pull, so 1,174 stored rows couldn't be re-checked. 167 games are graded. Calibration (n / games or player-games / hit / implied / SE by games):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 5609 / 167 / 62.8 / 65.7 / -0.8 | 10700 / 2008 / 61.0 / 65.2 / -3.8 |
| -250..-399 | 4723 / 167 / 74.5 / 75.8 / -0.4 | 6312 / 1919 / 71.4 / 75.7 / -4.1 |
| -400..-649 | 3981 / 167 / 81.6 / 83.1 / -0.5 | 4893 / 1839 / 79.2 / 83.3 / -4.3 |
| <=-650 | 4251 / 167 / 89.2 / 91.0 / -0.8 | 10021 / 1944 / 88.6 / 92.5 / -5.4 |

- Prop shades: x 61.0/65.2, 71.4/75.7, 79.2/83.3, 88.6/92.5. Team buckets are still under 2 SE by games, so there's no team shade.
- Groups at -150 and shorter (n / games / hit / implied): dog spread rungs 5589 / 167 / 83.6 / 83.0; favorites' spread rungs 529 / 109 / 62.4 / 70.4; game-total Overs 3121 / 167 / 74.8 / 77.9 (shade now x 74.8/77.9); Unders 3321 / 167 / 75.4 / 78.3; team-total Overs 2798 / 167 / 71.1 / 73.5; team-total Unders 2915 / 167 / 70.7 / 73.6; full-game moneylines 121 / 121 / 67.8 / 73.5; 1H moneylines 100 / 100 / 62.0 / 70.1 (shade now x 62.0/70.1).
- Dog alt-spread rungs at DK -250..-399: 1011 / 167 games, 78.7% vs 75.9% implied (cg >= 2.5: 81.2% vs 76.0%, 61 games). At -400..-649: 84.4% vs 83.4% (cg >= 2.5: 90.5% vs 83.2%, 70 games).
- Picked legs with a stored fair: **66-10** (76 legs) against a summed fair of 62.69. Still not overconfident.

**What shaped the 12-20 slate (10 games, two parlays: $100 / $50)**
- **Rest:** only Atlanta is on a back-to-back (it hosted Orlando on 12-19), and Atlanta's report was unfiled through 12:30 PM ET. Atlanta's game is pick'em only.
- **Three odds pulls (15:06, 16:30, 17:30 UTC), and the market moved.** Boston went 72.2% -> 73.0% -> 74.6% (Pinnacle no-vig; spread -7.5 -> -8.5), and the DK Detroit cushions lost their edge (`cg` +3.6 -> +2.2, EV -0.1% -> -2.6%). The likely cause is Duren (hamstring, questionable), but there was no public news. Detroit was the 9 AM favorite pairing; it was dropped under 3b. Houston also drifted (71.4% -> 73.2%), but DK's Toronto cushions held `cg` +4.2, so Toronto stays in the $100 parlay. The late swap must re-check Poeltl, Shead and Battle.
- **DK pulled the Memphis team-total Under 123.5 rung** between pulls (`cg` +3.2). The 122.5 rung was only about 1 point cheaper than the other books.
- **Milwaukee's tail, accepted and tracked:** since Turner went out, Milwaukee has lost by 27, 33 and 15 in 8 games (failing by 17+ in 2 of 8), against a model 18%. Over the season, though, the Bucks fail by 12+ at the league rate (5 of 29). If MIL +16.5 loses to a blowout, add a Milwaukee tail veto while Turner is out.
- **4b:** Castle 12+ points (guard) was the best prop in the morning (`cg` +4.7). It slid to `cg` +3.1, EV -1.9%, and it shares a game with the New Orleans cushion. Mitchell 25+ PRA (`cg` +3.4, 15 of 15) is the player leg. At -860 it's the one leg shorter than -700 in parlay 2, which only just clears the floor (0.971), hence $50.

## 2026-12-21 (Mon, week 10): week 9 review and grading 2026-12-20-nba
**12-20 record:** parlays **2-0, +$75.03** against an expected -$1.48. #1 ($100): Toronto +18.5 ✓ (won by 2) and Milwaukee +16.5 ✓ (lost by 15): +$55.93. #2 ($50): New Orleans +21.5 ✓ (lost by 13) and Mitchell 25+ PRA ✓ (34): +$19.10. Legs 4-0: team 3-0, props 1-0 (guard). Pick'ems **7-3** against 6.83 expected. Misses: HOU 0.73 (Toronto won by 2 with Poeltl back), MEM 0.64 (Phoenix won), and ATL 0.52, the late-swap flip against Pinnacle's 48%. Oklahoma City won.
- **Milwaukee's tail check survived:** MIL +16.5 lost by 15, a 1.5-point cover. Its CLV was -8.3 (Curry and Green were cleared). No Milwaukee veto, but it was close.
**CLV (12-20):** Toronto +18.5 -2.3, Milwaukee +16.5 -8.3, New Orleans +21.5 +0.1, Mitchell 25+ PRA -5.0 (fitted-ladder baseline). 1 of 4 positive.
**Underdog/fade scorecard:** first entry. ATL pick'em at 0.52 vs Pinnacle 0.48: lost.
**Line history:** +10,994 graded rows from the 12-20 snapshot went into `legs-2.csv` (305 prop rungs void for DNPs, 0 ungradable). The grader was rebuilt and matched all 4,376 stored 12-19 rows. It also grades 68 12-19 rows the old one voided (Wendell Carter Jr.'s name without the period), which were not re-added. 178 games are graded.
- Calibration (n / games / hit / implied / SE): team -150..-249 5943/177/63.0/65.7/-0.8; -250..-399 5006/177/74.6/75.8/-0.4; -400..-649 4219/177/81.6/83.1/-0.5; <=-650 4502/177/89.5/91.0/-0.7. Props 11340/2126/61.1/65.2/-4.0; 6680/2036/71.7/75.7/-4.2; 5187/1946/79.7/83.2/-4.1; 10625/2060/89.0/92.5/-5.9.
- **Prop shades now x 61.1/65.2, 71.7/75.7, 79.7/83.2, 89.0/92.5.** Team buckets are still under 2 SE, so there's no team shade.
- Groups: dog spread rungs 84.2% vs 83.0%; favorites' spread rungs 62.9% vs 70.4%; game-total Overs 74.1% vs 77.9% (shade x 74.1/77.9); Unders 75.8% vs 78.3%; full-game moneylines 68.2% vs 73.5%; 1H moneylines 63.6% vs 70.0% (shade x 63.6/70.0; -1.5 SE by games now); 1Q moneylines 55.4% vs 66.1% (-2.0 SE, 74 games; not used).

### Week 9 review (Dec 14-20; full report in nba/reports/2026-12-21-week.md)
- **Parlays 6-5, -$139.88 against an expected -$10.40.** This is the first losing week. Distinct legs went 15-4: team 13-3 (81.3% vs 82.4% implied), props 2-1. Two blowouts (Houston over Memphis on 12-18, Dallas over Chicago on 12-19) caused three of the five losses. The owner's weekly board total isn't visible to this routine.
- **Stake tiers:** $100 1-1 (-$44.07), $50 5-4 (-$95.80). Season: $100 6-1 (+$153.89), $50 26-9 (+$122.08).
- **Rest:** legs from teams on the second night of a back-to-back went 2-1; rested teams 13-3.
- **Pick'ems 36-19 against 35.71 expected:** calibrated. The season shortfall (110-67 vs 116.2) is in the coin-flip band (26-28).
- **CLV -2.03 over 19 legs (3 positive); cushions -1.83.** This is the fifth straight negative week for cushions, and the worst closes came from questionables resolving the wrong way (Davis out on 12-18, Curry/Green in on 12-20).
- **Leg-cost check:** season team legs 60-6 (90.9%) vs about 83.7% implied; props 11-4 (73.3%) vs 80.3%. Props stay at the 4b minimum.
- **Changes for week 10:** (1) A back-to-back team that has rested a starter on a back-to-back this season needs that starter confirmed before its cushion is used. (2) When the favorite has a questionable star, price the cushion as if he plays. (3) The one-game-per-parlay and B2B-$50 rules stay.

**What shaped the 12-21 slate (10 games, three $50 parlays)**
- **Eleven teams are on the second night of a back-to-back, and ten of them still hadn't filed a report at 12:30 PM ET.** Every DK-cheap cushion on the board belonged to one of them. The new rest-history check vetoed Indiana (rested four starters on 11-02) and New Orleans (rested Zion twice). Sacramento and Brooklyn passed it but stay at $50.
- **Unders are the B2B-proof legs.** For a game with a tired or resting team, an alt Under 17.5 points above the total gains from the news that hurts a cushion. Three of the seven legs are such Unders (MEM@NOP, DEN@LAC, IND@LAL). Track whether alt Unders in B2B games beat their 75.8% family rate.
- **Edge decay again, three times:** Phoenix +22.5 (`cg` +3.5 -> +1.8), Kuminga 12+ (+4.4 -> +1.7) and Coby White 15+ (+3.6 -> +2.6) all lost their DK discount between pulls, and DK pushed Towns' rebound ladder from -367 to -454. The last pull caught all of them.
- **Denver drifted 77.1% -> 78.5% with no news,** so the Clippers cushion was passed (3b); the Clippers Under was used instead. Track whether the Clippers cover +21.5.
- **4b player leg:** Towns 30+ PRA (big). Brunson went out on today's report, Towns has 30+ in 11 of his last 12, and DK (-680) is 4.5 points under four other books.

## 2026-12-22 (Tue, week 10): grading 2026-12-21-nba
**Record:** parlays **2-1, -$9.21** against an expected -$1.95 (each parlay's stored `ev`, using the post-swap -3.2% for #2). #1 ($50): Chicago +20.5 ✓ (lost 128-122, by 6) and Grizzlies-Pelicans Under 243.5 ✓ (192): +$18.80. #2 ($50): Milwaukee +23.5 ✓ (the swap-in; lost by 15) and Nuggets-Clippers Under 248.5 ✓ (214): +$21.99. #3 ($50): Towns 30+ PRA ✓ (47), Sacramento +26.5 ✗ (Orlando won 136-103, by 33) and Pacers-Lakers Under 247.5 ✓ (217): -$50. Legs (as published, 7 distinct): team 5-1, props 1-0 (big). Week 10 to date: parlays **2-1, -$9.21**. Season: parlays **34-11, +$266.75** against an expected -$48.59.
- **Why Sacramento lost:** the Kings were on the second night of a back-to-back with no report filed, and Orlando (without Banchero and Wagner) blew them out from the first quarter (38-24). The model gave a 27+ Orlando win about 12%, and Sacramento had failed by 12+ in 3 of 25 as a dog. It's variance on one leg, but **dog cushions from back-to-back teams are now 2-2 over 12-19..12-21** (Orlando ✓, Chicago ✗, Milwaukee ✓, Sacramento ✗) against about 85% implied, while rested dog cushions keep cashing. **Rule change:** a dog cushion from a team on the second night of a back-to-back whose report is unfiled at publish is no longer used at all (it was allowed at $50). If the report is filed and the team has no rest history, the 12-20 `cg` >= 3.5 / $50 rule still applies.
- **The Brooklyn swap cost nothing either way:** Brooklyn won outright by 17 even with Murphy and Brown resting, and Milwaukee +23.5 also cashed.
- **All three alt Unders won by 26-34 points but closed badly against us** (MEM@NOP -8.6, IND@LAL -6.6, DEN@LAC -1.6): main totals rose 1.5-3 points through the day as questionables were cleared. The Under family still hits 76.0% vs 78.3% implied in the line history, so the morning DK price is not the edge; the 17-point cushion is. Keep Unders, but don't read the 3-0 as skill.
**Pick'ems 7-3** against 7.10 expected. Misses: PHI 0.53 (coin flip; Charlotte by 11), POR 0.70 (Brooklyn won by 17 while resting two starters) and MIN 0.74 (Phoenix won by 6 at Minnesota without Gillespie; Edwards was out for Minnesota, as priced). None was foreseeable from news before tip. Season **117-70** against 123.4 expected. By band: 0.50-0.58 **27-29** (exp 30.0), 0.59-0.64 **22-15** (exp 22.8), 0.65+ **68-26** (exp 70.5). The shortfall is still mostly the coin-flip band (-3.0 wins over 56 picks, about -0.8 SE).
**CLV (12-21, as published):** Towns -6.9, Sacramento -4.9, Chicago -5.3, Brooklyn -8.3 (swapped out), MEM@NOP Under -8.6, IND@LAL Under -6.6, DEN@LAC Under -1.6; Milwaukee (swap-in) -0.1. **0 of 7 positive, average -6.0**, the worst day of the season. Season about **-2.02 over 86 legs (15 positive)**. Week 10: -6.0 over 7.
**Underdog/fade scorecard:** no new entries (every pick'em was within 3 points of Pinnacle).
**Line history:** +10,220 graded rows from the 12-21 snapshot went into `legs-2.csv` (814 prop rungs void for DNPs, 0 ungradable). The grader was rebuilt and matched **all 10,994 stored 12-20 rows** on every column. 187 games are graded. `legs-2.csv` is now about 18.3 MB, so the next snapshot starts `legs-3.csv`. Calibration (n / games or player-games / hit / implied / SE by games):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 6270 / 187 / 62.9 / 65.7 / -0.8 | 11891 / 2235 / 61.0 / 65.2 / -4.1 |
| -250..-399 | 5296 / 187 / 74.2 / 75.8 / -0.5 | 7033 / 2144 / 71.5 / 75.7 / -4.3 |
| -400..-649 | 4459 / 187 / 81.5 / 83.1 / -0.6 | 5446 / 2046 / 79.7 / 83.3 / -4.0 |
| <=-650 | 4749 / 187 / 89.4 / 91.0 / -0.7 | 11194 / 2164 / 88.9 / 92.5 / -5.2 |

- **Prop shades now x 61.0/65.2, 71.5/75.7, 79.7/83.3, 88.9/92.5.** Team buckets are still under 2 SE, so there's no team shade.
- Groups at -150 and shorter (n / games / hit / implied): dog spread rungs 6232 / 187 / 83.8 / 83.0; favorites' spread rungs 613 / 125 / 63.3 / 70.4; game-total Overs 3491 / 187 / 73.5 / 77.9 (shade now x 73.5/77.9); Unders 3718 / 187 / 76.0 / 78.3; team-total Overs 3131 / 187 / 70.5 / 73.5; Unders 3258 / 187 / 71.7 / 73.6; full-game moneylines 137 / 137 / 68.6 / 73.7; 1H moneylines 113 / 113 / 63.7 / 70.2 (shade x 63.7/70.2); 1Q moneylines 81 / 81 / 56.8 / 66.3 (not used).
- Dog alt-spread rungs at DK -250..-399: 1121 / 187 games, 78.6% vs 75.9% (`cg` >= 2.5: 79.0% vs 75.9%, 73 games). At -400..-649: 84.4% vs 83.4% (`cg` >= 2.5: 88.9% vs 83.2%, 82 games). Alt Unders: -250..-399 74.2% vs 75.8%; -400..-649 81.8% vs 83.4%.
- Picked legs with a stored fair: **77-11** (88 legs) against a summed fair of 72.76. Still not overconfident.

**What shaped the 12-22 slate (3 games, one $100 parlay)**
- **Three games means one parlay.** Under the 12-18 one-game-per-parlay rule, two 2-leg parlays need four games, so the slate is a single 2-leg parlay. TOR@WAS (7:10 PM ET) is pick'em only.
- **No back-to-back second nights.** All six teams played on 12-20 (Dallas on 12-19), and five of them (DAL, DET, OKC, TOR, WAS) play again tomorrow, so tonight is the first night. The 12-20/12-21 B2B rules vetoed nothing.
- **The board was tight.** All three spreads were under 3 points, and DK was no more than 2-3 points cheaper than the other books on any leg. At the 15:06 pull, the best pair cleared the floor by only 0.002. DK then lengthened both Unders (DET@OKC 236.5 -630 -> -592 -> -576, `cg` +1.6 -> +3.0), so the 17:25 pull put the pair at 0.998 x payout.
- **4b and the 60% team-leg rule collide on a one-parlay night.** Cooper Flagg 12+ rebounds+assists (-575, `cg` +3.1, 10 of his last 10, with Irving, Lively and P.J. Washington out) cleared the floor with the DET@OKC Under (0.978). But a 2-leg slate with one prop is only 50% team legs, and that's a leg-cost rule, which variety never overrides. So the parlay has no player leg. Week 10 still has a big (Towns) and no guard or wing.
- **Unders chosen by team tails:** TOR@WAS Under 238.5 priced the same (0.992 x), but Washington has gone 17+ over the closing total in 7 of 29 games (24%, against 16.5% league-wide). DAL/GSW is at 8 of 55, and DET/OKC at 7 of 56.

## 2026-12-23 (Wed, week 10): grading 2026-12-22-nba
**Record:** parlays **0-1, -$100** against an expected -$0.20. #1 ($100): Pistons-Thunder Under 236.5 ✗ (Detroit won 127-117, 244 total) and Mavericks-Warriors Under 244.5 ✗ (Dallas won 128-118, 246). Legs 0-2 (both team alt Unders). Week 10 to date: parlays **2-2, -$109.21** against an expected -$2.15; legs team 5-3, props 1-0. Season: parlays **34-12, +$166.75** against an expected -$48.79.
- **Why both Unders lost:** both games went 23-25 points over ESPN's closing total (218.5 -> 244, 222.5 -> 246), about a 1-in-10 outcome each by the 17.7-point residual sd. Neither loss came from news after publish. Most of the absences in both games were **defenders and rim protectors** (Duren, Holmgren, Jaylin Williams and Caruso; then Green, Horford and Melton), and both offenses scored 117-128 against short rotations. The 12-22 note said "any absence only lowers scoring". That holds when the missing players are scorers, not when they're the defense. **Change:** when an alt Under's case rests on absences, count only the missing scorers. Missing defensive bigs or stoppers count against the Under. Two alt Unders in one parlay is also a 28% joint miss at these prices, not a lock.
- CLV: DET@OKC Under 236.5 **-2.1** (no-vig 85.7% at publish, closed 83.6%); DAL@GSW Under 244.5 **+3.8** (84.3% -> 88.1% after Curry, Green and Horford were ruled out). 1 of 2 positive. Week 10: **-4.50 over 9 legs (1 positive)**. Season about **-1.95 over 88 legs (16 positive)**.
**Pick'ems 1-2** against 1.63 expected. TOR 0.52 (the late flip; Washington won by 7 as Quickley's 40 wasn't enough) and OKC 0.53 (Detroit won by 10) lost. DAL 0.58 (late flip) won. All were coin flips. Season **118-72** against 125.0 expected. Coin-flip band 0.50-0.58: **28-31** (exp 31.6, about -0.9 SE). The market-favorite rule stays, because the backtest band is 50.2% over 502 games.
**Underdog/fade scorecard:** no new entries (both flips followed Pinnacle).
**Line history:** +3,504 graded rows from the 12-22 snapshot went into the new `nba/history/legs-3.csv` (264 prop rungs void for DNPs, 0 ungradable; the 5 board games tipping 12-23 or later are skipped until final). The grader was rebuilt and matched **all 10,220 stored 12-21 rows** (the one difference is the swapped-out Brooklyn leg's `picked` flag). 191 games are graded. Calibration (n / games or player-games / hit / implied / SE by games):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 6367 / 190 / 62.8 / 65.7 / -0.8 | 12091 / 2272 / 61.1 / 65.2 / -4.1 |
| -250..-399 | 5379 / 190 / 74.1 / 75.8 / -0.6 | 7145 / 2178 / 71.6 / 75.7 / -4.4 |
| -400..-649 | 4529 / 190 / 81.4 / 83.1 / -0.6 | 5542 / 2081 / 79.7 / 83.2 / -4.4 |
| <=-650 | 4828 / 190 / 89.4 / 91.0 / -0.7 | 11380 / 2200 / 89.0 / 92.5 / -6.1 |

- **Prop shades now x 61.1/65.2, 71.6/75.7, 79.7/83.2, 89.0/92.5.** Team buckets are still under 2 SE, so there's no team shade.
- Groups (hit / implied, by bucket a..d): dog spread rungs 68.7/66.0, 78.4/75.9, 84.3/83.4, 91.1/91.9; favorites' spread rungs 57.8/65.2, 68.3/75.3, 76.2/82.8; game-total Overs 61.0/65.7, 71.5/75.8, 79.4/83.3, 85.7/89.5 (shaded by bucket); Unders 61.7/65.8, 73.5/75.8, 81.1/83.4, 87.3/89.5; team-total Overs 62.8/65.7, 72.4/75.8, 80.8/82.6; team-total Unders 62.8/65.7, 74.7/75.9, 80.4/82.7; 1H moneylines -150..-249 53.0/65.3 (-2.1 SE, shaded); 1Q moneylines 50.0/64.6 (not used).
- Picked legs with a stored fair: **77-13** (90 legs) against a summed fair of 74.45. Still not overconfident.

**What shaped the 12-23 slate (15 games, two $50 parlays)**
- **Six back-to-back second nights, and none had filed by the 12:15 PM ET report** (WAS, DET, OKC, TOR, DAL, GSW). Washington filed at 12:30 with Davis questionable, so the Cleveland TT Under's fair was shaded 1 point (no clean replacement existed). DK was 4.9-5.5 points cheaper than the other books on the Washington and Toronto cushions, the best prices on the board, and both were vetoed under the 12-21 unfiled-B2B rule. Track whether they cover (WAS +17.5..19.5, TOR +13.5..16.5).
- **Questionable-starter vetoes:** Sacramento (Sabonis) and Milwaukee (Herro, Ament), both with `cg` +3.5..+4.4.
- **Edge decay, two more cases:** Dallas TT Under 126.5 (`cg` +3.3 -> +2.2, with the market moving toward Dallas) and the Clippers +13.5 (`cg` +3.6 -> +0.9). The final pull caught both. The Thunder-Pelicans Under gained an edge instead: DK moved its total 3 points while Pinnacle moved 1.
- **The sim check removed four props** whose fitted fair beat their sim: Brandon Miller, Towns, Castle and Reaves (sims 79.7-81.1% against fair 86-87%). Davion Mitchell (sim 92.6%) is the 4b guard leg.
- **No 3-leg:** after the vetoes, only three team legs were near break-even, and a 3-leg plus two 2-legs needs at least four. Two 2-legs at 0.69 and 0.72 beat a version that reached three parlays with a market-moved Dallas TT and a Warriors Under missing its defensive bigs.
- **New Under rule applied:** OKC's missing defenders are weeks old and in its 4-of-29 tail rate, so the OKC-NOP Under was kept. The Warriors-Clippers Under (Green and Horford out, both recent) was passed.

## 2026-12-25 (Fri, week 10): grading 2026-12-23-nba
**Record:** parlays **2-0, +$43.45** against an expected -$1.80. #1 ($50): Portland +21.5 ✓ (lost 107-104 at Boston) and Davion Mitchell 15+ points+assists ✓ (21): +$20.91. #2 ($50): Washington +21.5 ✓ (lost by 13; swapped in at 6:30 PM ET for the Cavaliers team total Under 128.5, which would also have hit at 125) and Thunder-Pelicans Under 249.5 ✓ (206 total): +$22.54. Legs 4-0 (5-0 counting the swapped-out leg): team 3-0, props 1-0 (guard). Week 10 to date: parlays **4-2, -$65.76** against an expected -$3.95. Season: parlays **36-12, +$210.20** against an expected -$50.59. There were no NBA games on 12-24, so there was no 12-24 slate.
- **Skill or luck:** mostly variance going our way at small stakes. Each parlay expected about -$0.90. The late swap was the one real decision: Davis being ruled out moved the Cavaliers Under from -532 to -438, and the swap kept the parlay at the floor. Both would have cashed anyway.
- **What the vetoed back-to-back cushions did:** Washington +17.5..19.5 covered (lost by 13). Toronto +13.5..16.5 failed by 21+ (Memphis won by 37). Both teams were on the second night with no report filed, so the 12-21 veto rule goes 1-1 on these two; it stays.
- CLV: Portland +21.5 **-0.4** (78.5% -> 78.1%), Mitchell 15+ P+A **+1.3** (84.9% -> 86.1%), Cavaliers TT Under 128.5 **-3.0** (81.6% -> 78.6% at the swap, after Davis was ruled out), Thunder-Pelicans Under 249.5 **+3.3** (85.5% -> 88.8% after Zion was ruled out). 2 of 4 positive, average **+0.3**. That's the first non-negative day since 12-19. Week 10: **-3.03 over 13 legs (3 positive)**. Season **-1.85 over 92 legs (18 positive)**.
**Pick'ems 9-6** against 9.99 expected (about -0.5 SE). Misses: ORL 0.60 (Charlotte won by 15), MIA 0.73 (Chicago won 143-110), NYK 0.67 (Utah won by 13 with Brunson questionable), PHX 0.56 (coin flip; Indiana by 29), LAL 0.61 (Denver by 22; Doncic was hurt in the game), and GSW 0.61 (Clippers by 5). None was foreseeable from news before tip; Doncic's injury came during the game. Season **127-78** against 135.0 expected. Coin-flip band 0.50-0.58: **30-32** (exp 33.3). Today's flips went 2-1 (ATL and OKC won, PHX lost). The market-favorite rule stays.
**Underdog/fade scorecard:** no new entries. The OKC late flip followed Pinnacle, which moved to 56% after Zion was ruled out.
**Line history:** +16,470 graded rows from the 12-23 snapshot went into `nba/history/legs-3.csv` (389 prop rungs void for DNPs, 0 ungradable; the 5 Christmas games on that board are skipped until they're final). The grader was rebuilt and matched **all 3,504 stored 12-22 rows** on every column. 205 games are graded. Calibration (n / games or player-games / hit / implied / SE by games):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 6876 / 205 / 62.7 / 65.7 / -0.9 | 13045 / 2448 / 60.9 / 65.2 / -4.5 |
| -250..-399 | 5808 / 205 / 73.7 / 75.8 / -0.7 | 7688 / 2343 / 71.4 / 75.7 / -4.8 |
| -400..-649 | 4882 / 205 / 80.9 / 83.1 / -0.8 | 5974 / 2244 / 79.2 / 83.2 / -5.1 |
| <=-650 | 5205 / 205 / 88.5 / 91.0 / -1.2 | 12282 / 2370 / 88.8 / 92.5 / -6.7 |

- **Prop shades now x 60.9/65.2, 71.4/75.7, 79.2/83.2, 88.8/92.5.** Team buckets are still under 2 SE, so there's no team shade.
- **Props don't get cheaper when DK is cheaper.** Across every graded prop rung from -200 to -1100 (no threes or defense), the hit rate per DK implied point is about the same in every `cg` band: x 0.943 (`cg` < 2, 7,512 rungs), 0.949 (2-3, 1,564), 0.942 (3-4, 608), 0.940 (>= 4, 194). The consensus-ladder baseline overstates props by about 5 points (props with `cg` >= 4 have a stored `mkt` of 81.0% but hit 75.3%). A prop's DK discount isn't an edge by itself; it needs a player-specific reason.
- **Dog cushions are different.** At -200..-700, dog alt-spread rungs with `cg` >= 2 hit **80.7% against a stored no-vig 76.1%** (553 rungs, about 100 games; `cg` 2-3: 84.7% vs 75.8%, `cg` >= 3: 75.6% vs 76.4%). Rungs with `cg` < 2 hit 75.0% vs 74.8%. Rungs within a game are correlated, so this is about 1 SE, but it supports the +1 to +1.5 point shade the cushions have been getting. Game-total Unders with `cg` 2-3 have run 73.1% vs 79.6% (253 rungs, 47 games), so a cheap DK Under is not an edge either.
- Groups (hit / implied, by bucket a..d): dog spread rungs 68.3/66.0, 77.7/75.9, 83.3/83.4, 90.0/91.9; favorites' spread rungs 57.1/65.2, 68.2/75.3, 76.9/82.7; game-total Overs 61.7/65.7, 71.6/75.8, 78.9/83.4, 84.9/89.5 (shaded by bucket); Unders 61.1/65.8, 73.1/75.8, 81.0/83.4, 87.1/89.5; team-total Overs 62.4/65.7, 71.9/75.8, 80.1/82.6; Unders 63.3/65.7, 74.6/75.9, 80.2/82.7; 1H moneylines -150..-249 54.2/65.3 (shaded); 1Q moneylines 49.3/64.7 (not used).
- Picked legs with a stored fair: **82-13** (95 legs) against a summed fair of 78.65. Still not overconfident.

**What shaped the 12-25 slate (Christmas, 5 games, pick'ems only)**
- **Four usable games, and the one-game-per-parlay rule allows at most two 2-leg parlays.** Spurs-Knicks tips at noon ET, inside the 90-minute window, so it's pick'em only. Every team is on one day of rest (nobody played 12-24), and none of the ten plays 12-26.
- **No pair cleared the floor with clean legs.** The best pair that met the 0.58 joint target was Miami +16.5 (-364, 7 books, `cg` +3.7) with the Thunder team total Under 118.5 (-390, 3 books): fair 77.9% x 77.7% = 0.605, at 0.9696 x payout. That's counting a +1.5 dog-cushion shade and a +1.6 empirical shade on OKC's scoring. Pairs that cleared 0.97 (up to 0.980) all had a joint probability of 0.43-0.51. Between the 10:05 and 11:01 AM ET pulls, DK shortened Miami +12.5..16.5 by 5-11 cents (`cg` +3.3..4.2 -> +2.8..3.7) while OKC's Under 118.5 went -410 -> -390. The pair priced 0.968 then and 0.970 now: still short, and one more case of DK cushion edges decaying through the morning.
- **The cleanest leg on the board was a prop that didn't fit.** Giannis 20+ points (-416, 7 books, DK about 3.4 points under the median; 26 of 28 this season) priced around 0.99-1.00 with several team legs. But it sits in the Miami game, the 60% team-leg rule rules out a one-parlay slate with a prop, and no second parlay existed. Track whether he gets 20+ tonight.
- **Availability:** Doncic is out (quad), and Pinnacle has Lakers-Sixers at 50/50. Curry is questionable (elbow, 10:30 PM ET tip), so no Warriors cushions. Kuminga and DiVincenzo (season debut, likely minutes cap) are questionable for Minnesota. DeRozan is away from Denver. The official 10:00 and 11:00 AM reports were identical.
- **Pick'ems:** all market favorites. PHI 0.51 is a coin flip (Pinnacle 50/50, the other books 51% Sixers); SAS 0.63, BOS 0.67, MIN 0.62, DEN 0.64.

## 2026-12-26 (Sat, week 10): grading 2026-12-25-nba
**Record:** the Christmas slate had no parlays (pick'ems only), so parlays, profit and CLV are unchanged. Week 10 to date: parlays **4-2, -$65.76** against an expected -$3.95. Season: parlays **36-12, +$210.20** against an expected -$50.59.
- **The passed pair would have lost.** Miami +16.5 (the best leg of the near-floor pair at 0.9696 x) failed by 30: Boston won 131-85. The Thunder TT Under 118.5 cashed (114). Passing a parlay that missed the floor by 0.0004 was right this time. Giannis 20+ points (the clean prop with no slot) hit with 21 in 28 minutes, the blowout cutting his minutes.
**Pick'ems 4-1** against 3.07 expected. Miss: MIN 0.62 (OKC won 114-107 at Minnesota). It wasn't foreseeable from news. PHI 0.51 (coin flip) won by 22 with Doncic out for the Lakers. Season **131-79** against 138.1 expected. Coin-flip band 0.50-0.58: **31-32** (exp 33.8). The market-favorite rule stays.
**Underdog/fade scorecard:** no new entries.
**Line history:** +5,089 graded rows went into `nba/history/legs-3.csv`: 5,059 from the 12-25 snapshot (123 prop rungs void for DNPs, 0 ungradable) and the 30 board rows of the five Christmas games on the 12-23 snapshot. The grader was rebuilt and matched **all 16,470 stored 12-23 rows** (the one difference is the swapped-in Washington leg's `picked` flag). 210 games are graded. Calibration (n / games or player-games / hit / implied / SE by games):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 7015 / 210 / 62.6 / 65.7 / -1.0 | 13300 / 2501 / 60.8 / 65.2 / -4.6 |
| -250..-399 | 5919 / 209 / 73.7 / 75.8 / -0.7 | 7854 / 2396 / 71.5 / 75.7 / -4.8 |
| -400..-649 | 4979 / 209 / 81.0 / 83.1 / -0.8 | 6091 / 2287 / 79.1 / 83.2 / -5.3 |
| <=-650 | 5527 / 209 / 88.5 / 91.1 / -1.3 | 12539 / 2418 / 88.8 / 92.5 / -6.9 |

- **Prop shades now x 60.8/65.2, 71.5/75.7, 79.1/83.2, 88.8/92.5.** Team buckets are still under 2 SE, so there's no team shade.
- Groups at -150 and shorter (n / games / hit / implied): dog spread rungs 6989 / 209 / 82.5 / 83.0; favorites' spread rungs 669 / 140 / 62.9 / 70.2; game-total Overs 3901 / 209 / 73.6 / 77.9; Unders 4155 / 209 / 75.5 / 78.2; team-total Overs 3601 / 209 / 70.5 / 74.0; Unders 3752 / 209 / 72.2 / 74.2; full-game moneylines 157 / 154 / 67.5 / 73.3; 1H moneylines 126 / 63.5 / 70.0; 1Q moneylines 90 / 55.6 / 66.2 (not used).
- Picked legs with a stored fair: **82-13** (95 legs) against a summed fair of 78.65. Still not overconfident.

**What shaped the 12-26 slate (8 games, 7 usable, two $50 parlays)**
- **No back-to-back second nights:** nobody played 12-24 or 12-25. Blowout and rest worries came only from the injury report.
- **Questionable starters vetoed three of the cheapest cushions:** Toronto +11.5..15.5 (Poeltl, `cg` +2.4..2.7), Charlotte +13.5..14.5 (Allen, +2.1..2.6) and Chicago +17.5 (Wilson, Williams and Essengue). Track whether they cover.
- **The cheap legs sat in two games.** MEM-LAC (Clippers cushions, `cg` +4) and IND-UTA (Unders, +3) made the best pair, 0.676 at 0.974 x. Publishing two parlays without reusing a game meant splitting them and pairing each with weaker legs (0.695 and 0.630). Track whether the split costs us: if a pairing-the-best-two day keeps appearing, compare the pair alone at $100 with the split at $50 + $50.
- **The edge decayed on a prop and grew on a cushion:** Huerter's `cg` fell from +1.1 to +0.4 between pulls, while DK lengthened the Clippers cushions (`cg` +4.1 -> +4.6) with Pinnacle unchanged.
- **4b:** guard (Huerter). The week still has no wing leg.

## 2026-12-27 (Sun, week 10): grading 2026-12-26-nba
**Record:** parlays **1-1, -$22.88** against an expected -$2.90. #1 ($50): Clippers +21.5 ✗ (Memphis won 122-100, **by 22, a half-point miss**) and Raptors-Magic Under 234.5 ✓ (178): -$50. #2 ($50): Pacers-Jazz Under 248.5 ✓ (232) and Kevin Huerter 6+ points ✓ (7): +$27.12. Legs 3-1: team 2-1, props 1-0 (guard). Week 10 final: parlays **5-3, -$88.64** against an expected -$6.85. Season: parlays **37-13, +$187.32** against an expected -$53.49.
- **Why the Clippers lost:** a 6-23 team without Garland, Beal and Isaiah Jackson lost by 22, 12.5 points worse than the 9.5 close. The model gave that tail about 18%, and the Clippers already had 5 losses by 22+ in 29 games. It's variance on one leg, but it's the second Clippers cushion in a week flagged for a fat team tail, and it closed against us (-2.4). **Watch:** record each cushion's own tail rate (how often the team failed its spread by at least the cushion) next to the league rate, and grade the fat-tail cushions separately. If they trail their fair over 15+ legs, require `cg` >= 3.5 for them. Today's Thunder +31.5 has a fat tail (6 of 31 failures by 14+, 19% vs 15% league) with `cg` +2.4, so it's staked at $50 and counts toward that test.
- **The vetoed cushions all covered:** Toronto +11.5..15.5 (lost by 10), Charlotte +13.5..14.5 (won outright), Chicago +17.5 (lost by 9). The questionable-starter veto cost three covers yesterday. It's 3 legs, so the rule stays, but it now has a track record to watch: count vetoed-cushion results in the week 11 review.
- CLV: Clippers +21.5 **-2.4**, Raptors-Magic Under **-0.3**, Pacers-Jazz Under **+0.2**, Huerter 6+ **+0.1**. 2 of 4 positive, average -0.6. Week 10: **-2.46 over 17 legs (5 positive)**. Season **-1.80 over 96 legs (20 positive)**.
**Pick'ems 6-2** against 5.00 expected. Misses: POR 0.67 (Washington won 123-113 without Davis and George; Pinnacle closed at 71.6% for Portland) and ATL 0.66 (Charlotte won by 4 without White, Knueppel and Allen). Neither was foreseeable from news; both closed toward our side. Coin flips went 3-0 (IND, BKN, DAL). Season **137-81** against 143.1 expected. Coin-flip band 0.50-0.58: **34-32** (exp 35.5). The market-favorite rule stays.
**Underdog/fade scorecard:** no new entries.
**Line history:** +7,634 graded rows from the 12-26 snapshot went into `nba/history/legs-3.csv` (93 prop rungs void for DNPs, 0 ungradable). The grader was rebuilt and matched all 16,500 stored 12-23 rows (146 field differences: None vs blank, plus one ESPN stat correction for Champagnie). 219 games are graded. Calibration (n / games or player-games / hit / implied / SE by games; props exclude threes and defense this time):

| Bucket | Team | Props |
|---|---|---|
| -150..-249 | 7169 / 218 / 63.3 / 65.8 / -0.8 | 9747 / 2546 / 60.8 / 65.0 / -4.5 |
| -250..-399 | 6096 / 216 / 74.2 / 75.8 / -0.6 | 6556 / 2394 / 72.2 / 75.8 / -4.1 |
| -400..-649 | 5151 / 216 / 81.4 / 83.1 / -0.7 | 5556 / 2287 / 79.1 / 83.3 / -5.3 |
| <=-650 | 5705 / 216 / 88.8 / 91.1 / -1.2 | 11895 / 2487 / 88.8 / 92.5 / -7.0 |

- **Prop shades now x 60.8/65.0, 72.2/75.8, 79.1/83.3, 88.8/92.5.** Team buckets are still under 2 SE, so there's no team shade. Favorites' spread rungs still get the 62.9/70.2 group haircut, which is why no favorite alt spread made the pool.
- Picked legs with a stored fair: **85-14** (99 legs) against a summed fair of 81.91. Still not overconfident.

**What shaped the 12-27 slate (12 games, two $50 parlays)**
- **Eleven teams on the second night of a back-to-back** (BKN, CHA, WAS, ORL, UTA, ATL, POR, DET, IND, LAC, MEM). Every DK-cheap cushion on the board at 10 AM (Indiana, Washington, the Clippers, Charlotte, Atlanta and Brooklyn, all `cg` +2..+4) was one of theirs, and all were passed under the unfiled-B2B rule. Orlando and Washington filed by 12:30 PM ET; Utah, Portland, Detroit, Indiana, Memphis, the Clippers, Atlanta, Charlotte and Brooklyn still hadn't. Track whether those cushions cover.
- **Ware's upgrade unlocked Milwaukee.** The Bucks' cushions were vetoed at 10 AM (Ware questionable), then he went to available at 11:45. In the same window the other books moved Orlando from -8 to -9 while DK's ladder lagged, so `cg` widened from +3 to +4..5. No news explained the move, so the leg stays at $50.
- **Edge decay again:** the Jazz-Kings Unders went from `cg` +3.6..4.3 (16:48 UTC) to +1.4..2.4 (17:35) as DK shortened Under 254.5 from -578 to -680. Bucks +24.5 dropped to 2 books. The final pull caught both, and the pair moved to Bucks +21.5 with the Hawks-Spurs Under.
- **A 3-leg existed only with the Wizards-Cavaliers Under,** which was dropped: Washington games have gone 13+ over the close in 10 of 32 (31% vs 22.5% league), and Davis (who missed 12-26) is the defensive big in question. The other candidate 3-leg (OKC + MIL + UTA Under, 0.63) was all team legs, which 4b forbids.
- **4b:** wing (Gui Santos, F). That's the week's first wing leg; week 10 had big (Towns), guards (Mitchell, Huerter) and wing (Santos).

## 2026-12-28 (Mon, week 11): week 10 review and grading 2026-12-27-nba
**12-27 record:** parlays **2-0, +$43.95** against an expected -$2.40. #1 ($50): Thunder +31.5 ✓ (Oklahoma City won 119-102 at Houston without six rotation players) and Gui Santos 6+ points ✓ (14): +$24.08. #2 ($50): Bucks +21.5 ✓ (lost by 21, **a half-point cover**) and Hawks-Spurs Under 239.5 ✓ (228): +$19.87. Legs 4-0: team 3-0, props 1-0 (wing).
- The Thunder cushion was a fat-tail cushion (19% vs 15% league), and it covered by 48. The fat-tail tally is 1-1. The Bucks covering by a half point is the second half-point result in two days (the Clippers missed by a half on 12-26). That's variance, not a signal.
- CLV: Thunder +31.5 **-0.9**, Santos 6+ **-0.1**, Bucks +21.5 **+0.7**, Hawks-Spurs Under **+4.4** (closed at -1020). 2 of 4 positive. Season **-1.69 over 100 legs (23 positive)**.
**Pick'ems 9-3** against 8.35 expected. Misses: HOU 0.89 (Oklahoma City won by 17), MIA 0.76 and MIN 0.52 (coin flip, lost by 1). The Houston miss is the biggest upset of the season: a 9-to-1 favorite against a team missing Gilgeous-Alexander, Holmgren and both Williamses. It wasn't foreseeable. Season **146-84** against 151.45 expected. Coin-flip band **37-33** (exp 37.3). The market-favorite rule stays.
**Line history:** +12,366 graded rows from the 12-27 snapshot went into `nba/history/legs-3.csv` (677 prop rungs void for DNPs, mostly Oklahoma City players; 0 ungradable). The grader was rebuilt and matched all 7,634 stored 12-26 rows exactly. 230 games are graded. Team buckets (n / games / hit / implied): 7638/230/63.3/65.7, 6459/228/74.1/75.8, 5441/228/81.5/83.1, 6001/228/89.0/91.1, all within 1 SE by games, so there's no team shade. Props: 10236/2672/60.8/65.0, 6880/2514/72.2/75.8, 5847/2409/79.2/83.3, 12524/2615/88.8/92.5. **The prop shades stay at x 60.8/65.0, 72.2/75.8, 79.2/83.3, 88.8/92.5.** Favorites' spread rungs 62.6% vs 70.3%; game Overs 74.0% vs 77.8%; Unders 76.6% vs 78.2%; dog spread rungs 82.9% vs 83.0%. Picked legs with a stored fair: **89-14** (103 legs) against a summed fair of 85.2.

### Week 10 review (Dec 21-27; full report in nba/reports/2026-12-28-week.md)
- **Parlays 7-3, -$44.69 against an expected -$9.25.** Distinct legs went 17-4: team 13-4 (76.5% vs 84.0% implied: cushions 6-2, alt Unders 7-2) and props 4-0 (one each from guard x2, wing and big). The $100 parlay (two Unders on 12-22) lost, and the $50s went 7-2 (+$55.30). Season: $100 6-2 (+$53.89), $50 33-11 (+$177.38).
- **Rest:** team legs involving a back-to-back team went 7-1; fully rested 6-3.
- **Leg cost:** team `cg` +3..5 went 6-3 and +2..3 went 7-1. Season team legs 73-10 (88.0%) vs about 83.8% implied; props 15-4. Props stay at the 4b minimum (still under 60 legs).
- **Vetoed cushions (12-26/27):** about 6-3 at their cheapest rungs. Atlanta (lost by 36) was the disaster the rule avoided. The rule stays.
- **Pick'ems 36-17 against 35.14:** calibrated. **CLV -1.80 over 21 legs** (8 positive); recomputed against the stored snapshots it's -1.01. The last five days were about +0.4 on team legs, the first non-negative stretch.
- **Changes for week 11:** (1) at most one alt Under per parlay (the 12-22 double-Under loss); (2) stakes stay at $50-$100; (3) props stay at the 4b minimum; (4) the unfiled-B2B veto stays, with vetoed cushions logged.

**What shaped the 12-28 slate (4 games, two $50 parlays)**
- **Four of the eight teams were on the second night of a back-to-back,** and three (GSW, MIN, DEN) still hadn't filed at 1 PM ET. The cheapest legs on the board were all theirs: Warriors +14.5..23.5 (`cg` +3..3.9, up to 1.009 x) and Wolves +11.5..13.5. All were passed. Track whether they cover.
- **Cleveland filed at 1:00 PM ET** with only Tyson and Tomlin out, which unlocked the Cavaliers cushions (`cg` +3.2..3.5) and a Harden prop. Before that filing, no pair on the board cleared 0.97.
- **Edge decay twice:** DK shortened the Wolves-Nuggets Under ladder within an hour of the open (`cg` +4.3 -> +2.4, with Pinnacle unchanged), and moved Toronto from -4.5 to -3.5, which killed the Pelicans cushions' `cg` (+2.2..2.6 -> +0.4..0.6). The 10 AM board had pairs at 0.97+ that were gone by noon.
- **The 60% team-leg rule shaped the split:** the best single pair (Cavaliers +22.5 + Zion 3+ rebounds, 0.706) would have forced the second parlay to 50% team legs, so the Cavaliers cushion went with the Under and Harden went with the Suns team-total Under.
- **No 3-leg:** the only 3-leg near the targets needed a same-game Cleveland pair, which drops to 0.91 x after the trim.
- **4b:** guard (Harden). Week 11 still needs a wing and a big.


## 2026-12-29 (Tue, week 11): grading 2026-12-28-nba
**Record:** parlays **2-0, +$53.14** against an expected -$2.20. #1 ($50): Cavaliers +22.5 ✓ (lost by 14) and Wolves-Nuggets Under 249.5 ✓ (214): +$21.24. #2 ($50): Harden 20+ P+A ✓ (28) and Suns team-total Under 124.5 ✓ (110): +$31.90. Legs 4-0: team 3-0, props 1-0 (guard).
- CLV: Cavaliers +22.5 **-0.1**, Wolves-Nuggets Under **+1.4**, Harden **-2.8** (closed at -261), Suns TT Under **-0.1**. 1 of 4 positive, average -0.4. Season **-1.64 over 104 legs (24 positive)**.
- **The unfiled-B2B vetoes:** Warriors +14.5..23.5 covered (lost by 3) and Wolves +11.5..13.5 covered (won by 12). The rule cost two covers on 12-28; it's 3-3 over its last six vetoed cushions. It stays, since the downside it guards against (Atlanta, 12-27) is a 30-point loss.
**Pick'ems 3-1** against 2.78 expected. Miss: DEN 0.66 (Minnesota won 113-101 without Edwards). Not foreseeable from news. Season **149-85** against 154.2 expected. The coin-flip band was untouched.
**Line history:** +4,814 graded rows from the 12-28 snapshot went into `nba/history/legs-3.csv` (50 voids, 0 ungradable). The grader was rebuilt and matched all 12,366 stored 12-27 rows exactly. 235 games are graded. Team buckets (n / games / hit / implied): 7604/234/63.4/65.8, 6511/232/74.0/75.8, 5526/232/81.4/83.1, 6099/232/88.9/91.1, all within about 1 SE by games, so there's no team shade. **Prop shades now x 60.8/65.0, 72.1/75.8, 79.3/83.3, 88.8/92.5.** Favorites' spread rungs 62.5% vs 70.3%; game Overs 73.8% vs 77.8%; Unders 76.5% vs 78.2%; dog spread rungs 82.9% vs 83.1%. Picked legs with a stored fair: **93-14** (107 legs) against a summed fair of 88.4.

**What shaped the 12-29 slate (9 games, two $50 parlays)**
- **The week-10 "price the favorite's questionable star as playing" rule decided the slate.** DK's Kings ladder (`cg` +3.3..4.1) and the Blazers team-total Under (`cg` +3.0) were 1.00 x as posted, but fall to 0.96-0.97 x with Embiid and James (+2.0) or Lillard (+1.0) playing. Track the Kings +19.5..21.5 and the Portland TT Under 123.5 to see what the rule cost.
- **Noon upgrades unlocked Chicago** (Claxton to probable), the second day in a row that a midday report opened a team's cushions. The Orlando cushions and the Bulls-Hawks Unders lost their DK edge between 15:06 and 17:14 UTC (edge decay again).
- **Shared Nets leg:** the 60% team-leg rule plus the star-shift left only two team legs at 0.97+, so Brooklyn is in both parlays. If BKN loses by 22+, add the rule from 12-14: cap a shared-game day at one $50 parlay plus one $50 parlay with a different team leg, even if that means a weaker prop parlay.
- **The EV guardrail cut the big:** Ware 10+ P+A (-650) had fair 85.6% vs 87.9% no-vig (-2.25 points), so Coward (wing) went in instead. Week 11 still needs a big.
- **No 3-leg:** the best combination from three different games reached about 0.96 x.

## 2026-12-30 (Wed, week 11): grading 2026-12-29-nba
**Record:** parlays **2-0, +$50.45** against an expected -$2.25. #1 ($50): Cedric Coward 12+ ✓ (19) and Nets +21.5 ✓ (lost by 14): +$21.70. #2 ($50): Bulls +15.5 ✓ (lost by 1) and Nets +19.5 ✓: +$28.75. Legs 4-0: team 3-0, props 1-0 (wing).
- CLV: Coward **-5.0**, Bulls +15.5 **-0.7**, Nets +19.5 **-4.5**, Nets +21.5 **-3.2**. 0 of 4 positive, average -3.35. Season **-1.70 over 108 legs (24 positive)**. Lillard and Wembanyama being cleared moved the market against three of the four legs. The wins were luck on price; the shared Nets leg covered by 7.5.
- **The star-shift rule paid:** Kings +19.5..21.5 (vetoed once Embiid and James were priced as playing) lost by 43, and the Blazers TT Under 123.5 lost (132). Ware 10+ P+A (cut by the EV guardrail) hit (21).
**Pick'ems 7-2** against 5.92 expected. Misses: MIA 0.53 (coin flip, lost by 16) and HOU 0.58 (lost by 18 at the Lakers). Season **156-87** against 160.1 expected. Coin-flip band 1-1 today.
**Line history:** +10,121 graded rows from the 12-29 snapshot went into `nba/history/legs-3.csv` (290 voids for DNPs, 0 ungradable). The grader was rebuilt and matched all 4,814 stored 12-28 rows exactly. 244 games are graded. Buckets over every graded row, main and alt (n / games / hit / implied): team 8067/243/63.1/65.7, 6829/241/73.9/75.8, 5757/241/81.1/83.1, 6325/241/88.6/91.1, all within about 1 SE by games, so there's no team shade. Props 15311/2875/60.9/65.2, 9044/2758/71.4/75.7, 7011/2636/79.2/83.2, 14423/2790/88.9/92.5. This counts main lines too, which is why n differs from earlier days. **Prop shades now x 60.9/65.2, 71.4/75.7, 79.2/83.2, 88.9/92.5.** Favorites' spread rungs 63.0% vs 70.3%; game Overs 73.5% vs 77.8%; Unders 76.4% vs 78.2%; dog spread rungs 82.5% vs 83.1%. Picked legs with a stored fair: **97-14** (111 legs) against a summed fair of 91.6, so we're not overconfident.

**What shaped the 12-30 slate (6 games, $100 + $50)**
- **Three of the twelve teams were on the second night of a back-to-back** (CHI, PHI, HOU), and none had filed by the 12:00 PM ET report. DK's Bulls ladder (+19.5..23.5, `cg` +3.1, up to 1.007 x) was passed under the unfiled-B2B rule. Track it.
- **The noon report killed the Pelicans:** Bey went from questionable to out and Porter Jr. (starter) became questionable, so the NOP cushions (+15.5..21.5, `cg` +3.0..3.3, about 1.00 x at 10 AM) and Porter's ladder (`cg` +3.6) were vetoed. That's the third straight day a midday report changed the slate.
- **The Davis trade** (to Golden State; Green, Porzingis and Moody to Washington, none with their new teams) left the Wizards and Warriors in flux. All Wizards and Raptors legs were passed (George and Quickley are questionable starters). Warriors cushions were kept: their rotation is the same one that lost by 3 to Phoenix on 12-28. But Pinnacle moved HOU -7 to -8 between 15:06 and 17:03 UTC with no news found, and DK lagged (`cg` +3.5). That's the 12-21 "unexplained move" pattern, so the leg is in the $50 parlay. Track it.
- **The one-game-per-slate rule held.** The best single pairs (Warriors +17.5 with Ace Bailey 10+, 1.019 x; Jazz +16.5 with Warriors +17.5, 1.018 x) would have put the Utah game in both parlays. The rule-compliant split cost about 3 points of EV across the two parlays (min 0.979 x vs 0.992).
- **No 3-leg:** the six games, five of them partly vetoed, couldn't supply seven legs from different games.
- **4b:** guard (Derrick White). Week 11: guard x2 (Harden, White), wing (Coward). Still no big.

## 2026-12-31 (Thu, week 11): grading 2026-12-30-nba
**Record:** parlays **1-1, -$76.06** against an expected -$1.85. #1 ($100) lost: Jazz +15.5 ✓ (lost by 4) and **Derrick White 10+ points ✗ (5 in 28 minutes)**. #2 ($50) won: Warriors +17.5 ✓ (won by 1) and Sixers-Suns Under 240.5 ✓ (240, by a half point): +$23.94. Legs 3-1: team 3-0, props 0-1 (guard).
- **The White miss was variance, not news.** He started, played his usual 28 minutes, and was healthy and off the report. Boston won by 15 while Pritchard scored 27 off the bench. It's the first prop loss since 12-22 (props now 20-5 season). It was the $100 parlay, so the bigger stake took the loss.
- **Two half-point escapes:** the Under 240.5 landed on 240, and the Warriors won outright when +17.5 was needed. That's the third and fourth result within a point in five days. That's variance, not a signal.
- CLV: Jazz +15.5 **-1.0**, White **+0.6**, Under 240.5 **-0.7**, Warriors +17.5 **+5.8** (closed -620; the Davis trade left Houston short and Pinnacle moved hard toward Golden State). 2 of 4 positive, average +1.16, the first positive day since 12-27. Season **-1.60 over 112 legs (26 positive)**.
- **The "unexplained Pinnacle move" leg (Warriors) won with +5.8 CLV.** It stays a $50-only leg until it has a longer record.
**Pick'ems 5-1** against 4.24 expected. Miss: HOU 0.73 (lost 106-105 at Golden State). Not foreseeable: the trade-depleted Warriors won by 1. Season **161-88** against 164.3 expected. Coin-flip band 1-0 today (PHX 0.57 won).
**Line history:** +6,465 graded rows from the 12-30 snapshot went into `nba/history/legs-3.csv` (500 prop rungs void for DNPs, 0 ungradable). The grader was rebuilt and matched all 10,121 stored 12-29 rows exactly. Buckets over every graded row (n / games / hit / implied): team 8265/249/63.3/65.7, 7003/247/74.2/75.8, 5900/247/81.4/83.1, 6474/247/88.9/91.1, all within about 1 SE by games, so there's no team shade. Props 15683/60.9/65.2, 9257/71.5/75.7, 7178/79.4/83.2, 14758/89.0/92.5. **Prop shades now x 60.9/65.2, 71.5/75.7, 79.4/83.2, 89.0/92.5.** Favorites' spread rungs (-150 and shorter) 64.1% vs 70.2%; game Overs 73.7% vs 77.8%; Unders 76.9% vs 78.3%; dog spread rungs 83.0% vs 83.1%. Picked legs with a stored fair: **100-15** (115 legs) against a summed fair of 94.8, so we're not overconfident.

**What shaped the 12-31 slate (8 usable games, $100 + $50)**
- **One cheap market on the board.** Only DK's Bucks cushions (+17.5..22.5, `cg` +3.0..4.2) cleared break-even. Every other team leg cost 1-2.5 points (best 0.96-0.98 x), so no pair without a Bucks leg reached 0.97. Both parlays use the Milwaukee game at different rungs (+21.5 and +18.5). If ATL wins by 22+, add the 12-14 cap: on a shared-game day, publish one parlay rather than two.
- **Three unfiled back-to-back teams again** (NYK, PHX, NOP), and none had filed by noon. Towns 12+ (0.990 x) and the LAL/NOP Under 246.5 (0.975) were vetoed. Track them.
- **Edge decay on a prop:** Klay's P+A 9.5 lost its DK edge between 15:06 and 16:15 UTC (FD moved toward DK, `cg` +2.3 to +1.0). The P+R 9.5 kept +2.1 and took the slot.
- **The questionable-starter veto cut the Kings cushions** (Murray and Hunter Q; +13.5..16.5 at up to 0.979 x). Track them.
- **4b:** guard (Thompson). Week 11 still has no big; the best bigs (Gobert, Carter Jr.) were 0.97-0.98 x.

## 2027-01-01 (Fri, week 11): grading 2026-12-31-nba
**Record:** parlays **2-0, +$80.90** against an expected -$1.75. #1 ($100): Bucks +21.5 ✓ (lost 128-111, by 17) and Klay Thompson 10+ P+R ✓ (**exactly 10**): +$51.67. #2 ($50): Bucks +18.5 ✓ and Nuggets-Wolves Under 249.5 ✓ (237): +$29.23. Legs 4-0: team 3-0, props 1-0 (guard). The shared Bucks game covered both rungs by 1.5 and 4.5 points.
- **Another half-point escape:** Klay needed 10 and got 10. That's the fifth result within a point in six days. It's variance, not a signal; expected profit on the day was -$1.75.
- CLV (clp minus the no-vig market at publish): Bucks +18.5 **-0.6**, Bucks +21.5 **-0.4**, Under 249.5 **+0.7**, Klay **+0.1**. 2 of 4 positive, average -0.06. Week 11 **-0.67 over 16 legs** (5 positive). Season **-1.55 over 116 legs (28 positive)**.
- **Vetoes tracked:** Towns 12+ (unfiled NYK B2B) hit (24), and the Lakers-Pelicans Under 246.5 (unfiled NOP B2B) hit (227), so the unfiled-B2B rule cost two winners. The Kings cushions +13.5..16.5 (questionable-starter veto) lost by 24, so that rule saved a loss. Over its recent record, the unfiled-B2B rule has cost covers more often than it saved them; the downside it guards against is still the 30-point loss.
**Pick'ems 7-2** against 5.94 expected. Misses: IND 0.54 (Orlando won by 25 without Banchero and Wagner) and NYK 0.56 (Phoenix by 19, both teams on a B2B). Both were coin-flip-band market favorites. Coin-flip band 2-2 today (DEN and OKC won). Season **168-90** against 170.2 expected.
**Line history:** +8,846 graded rows from the 12-31 snapshot went into `nba/history/legs-3.csv` (558 prop rungs void for DNPs, 0 ungradable). The grader was rebuilt and matched all 6,465 stored 12-30 rows. The only differences were 106 stat fields for White, Pritchard and Robinson in BOS-CHI, where ESPN has since corrected the box score. Stored rows weren't edited (the file is append-only). Buckets over every graded row (n / games / hit / implied): team 8527/257/63.4/65.7, 7229/256/74.4/75.8, 6096/255/81.5/83.1, 6676/255/88.8/91.1, all within about 1 SE by games, so there's no team shade. Props 16202/61.0/65.2, 9555/71.5/75.7, 7414/79.4/83.2, 15217/89.1/92.5. **Prop shades now x 61.0/65.2, 71.5/75.7, 79.4/83.2, 89.1/92.5.** Over -150..-1100: favorites' spread rungs 64.2% vs 70.2%, game Overs 74.2% vs 77.6%, Unders 75.8% vs 78.0%, dog spread rungs 79.5% vs 79.3%. The favorite-spread and Over shades are updated to these ratios. Picked legs with a stored fair: **104-15** (119 legs) against a summed fair of 98.0, so we're not overconfident.

**What shaped the 01-01 slate: pick'ems only (6 games)**
- **Four of the twelve teams were on the second night of a back-to-back** (SAS, ORL, LAC, MIL), and every cheap DK cushion on the 10 AM board was theirs: Magic +11.5..20.5 (`cg` +3.3..3.8, up to 1.013 x), Clippers +14.5..21.5 (+3.1..4.0, up to 1.014 x) and Bucks +21.5..25.5 (`cg` +3.7 at 16:27, +2.0 by 17:50). None had filed at 10 AM.
- **Filing times:** San Antonio at 12:15 PM ET (Castle and Champagnie out, rest; the line moved -12.5 to -11 within minutes). Orlando at 12:45 (no change, no rest). The Clippers at 1:00, **with Garland (starting PG, 28 minutes on 12-31) out** and Baba Miller out. Milwaukee hadn't filed by 1:00.
- **Edge decay, the seventh time:** by 11:30 AM the other books had moved to DK on Orlando (`cg` +3.5 -> +2.3..2.9) as Pinnacle went DET -7.5 -> -6.5. Once Orlando filed clean, its cushions were below the `cg` >= 3.5 needed for a filed B2B dog.
- **The Clippers' edge was the Garland news the market hadn't priced yet.** At the 1 PM filing, Pinnacle (cached at 17:50 UTC) still had LAC +9.5. Pricing Garland out at 1.5 points takes the cushions from 1.00-1.01 x to 0.95-0.96, so they were passed as a stale price, not an edge. Track LAC +18.5/+19.5.
- **Star-shift rule:** Tatum (questionable, rest) priced as playing (1 point) took the Jazz cushions (`cg` +3.3..5.0) from 0.99-1.00 x to 0.96-0.98. Eason (Q) at 0.5 points did the same to the Dallas cushions.
- **The one pair that cleared 0.97 broke the 60% team-leg rule:** Jazz +20.5 (-418, 0.980 x) with LeBron 12+ points (-415, 10 of his last 10, 0.995 x) reached 0.975 x and 0.63 joint. As the only parlay, that's 50% team legs. The best two-team pair (Jazz +20.5 with a Magic-Pistons Under) was 0.953. Following 12-03/12-04/12-12, the floor and the team rule win: pick'ems only. Track the LeBron/Jazz pair.
- **Suggs was passed on evidence, not rules:** his 10+ points ladder priced at 1.005 x on a 15-game sim, but he's scored 8, 9, 10 and 8 since Banchero and Wagner went out (he's facilitating: 13 assists on 12-31). The sim's 15-game window missed the role change. Lesson: **when a teammate absence is under 3 games old, check the prop against the games since the absence, not only the rolling window.**
- **4b:** no player legs today. Week 11: guard x3 and wing x1. Still no big.

