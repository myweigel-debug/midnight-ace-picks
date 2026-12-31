# Lessons learned

## Week 9 notes (seeded by the owner)
- Week 9 went winless. The parlays were EV-maximizing long shots (avg ~16% hit chance) built on model edges over the market that didn't hold up.
- Several Sunday games were played in heavy rain and the unders hit. The forecasts were available and the picks didn't account for them: weather deserved far more weight, on totals and on every passing, receiving and kicking leg.

## 2026-11-03 review: ESPN Week 8 slates (2026-10-27-tue / -wed / -sat, graded from ESPN box scores)
These are the slates the owner's notes call "Week 9". ESPN numbers the Oct 29 - Nov 2 games Week 8.

**Record**
- Parlays went 1-12. The only win was wed-2 (Ollie Gordon U10.5 rec yds + Tee Higgins O79.5 rec yds). The 13 parlays had an average claimed hit chance of 16%.
- Legs went 19-20:

| Group | W-L |
|---|---|
| Receiving | 9-3 |
| Rushing | 4-1 |
| Kicker | 2-0 |
| Defense | 1-3 |
| QB | 1-4 |
| Team | 2-9 |

- Pick'ems went 9-4 (69%) against an average stated confidence of 65%, so roughly calibrated. There were no underdog picks.
- The four misses: DAL at 72% (lost 30-33 in OT to ARI after Minshew came on), NYJ at 55%, KC at 52% (a coin flip) and SEA at 60% (lost 17-34 to CHI).

**Closing-line value:** only 2 legs carried a closing price, and both moved our way (JSN +126 to +112, Darnold INT -107 to -119). That sample is too small to read anything from.

**Why legs lost**
- **Team unders and alt underdog spreads went 2-9.** These were model leans against the market:
  - MIN +1.5 and MIN +3, where the model had Minnesota better than the market did.
  - The DEN, BUF, DAL and NE team-total unders.
  - MIA +2.5.

  Most of them lost by a wide margin: BUF scored 36, DEN 28, DAL 30. These losses were foreseeable, because the market was right and the model was not.
- **QB pass-TD unders went 0-3**, each losing to exactly 2 TDs. That is a high-variance market.
- **Defense:** the sack and tackle overs at plus money went 1-3, and Bishop finished with 2 tackles against a 7.5 line. These were long shots.
- **Big-rung or small-role receiving overs** that lost:
  - Keon Coleman went for 4 yards.
  - Jaylen Warren had 0 receiving yards.
  - Elijah Higgins' longest catch was 6 yards.
- **Low alt rungs mostly hit**, with two exceptions:
  - Malik Washington 25+ and Justice Hill 5+ hit.
  - Maye 15+ rush yards lost (5 yards, in a rain game).
  - PHI team total over 13.5 lost (10 points, with McKee at QB).

**What I'm doing differently (from 2026-11-03-tue)**
1. Build parlays for hit rate. Every leg is 0.78-0.85 fair, built from low alt rungs of high-volume starters and favorites' moneylines. 2-leg parlays target 0.65 or better.
2. Use no team unders or underdog spreads that rest on the model disagreeing with the market. The market gets about 80% of the weight, and the shade is capped at 6 points.
3. Avoid TD props, sacks, longest-reception markets and plus-money tackle legs.
4. In rain or wind, avoid passing, rushing-QB and receiving overs, and lean on that game's unders only when the forecast is firm.
5. For QB changes (McKee, Fagnano), fade the affected offense only through legs the market already agrees with.

## 2026-11-05 review (Thursday run, ESPN Week 9)
**Record:** nothing new to grade. Every Week 8 game was already graded on 2026-11-03: parlays 1-12, legs 19-20, pick'ems 9-4. The 2026-11-03-tue slate's games are all Week 9 (Thu Nov 5 – Mon Nov 9), and none has kicked off yet. No `cl` stamps exist yet, so there is no new CLV data.

**What I'm applying this run**
- **Hit rate first.** Legs are low rungs on starters who cleared the rung in every or nearly every game this season:
  - Irving 45+ rush yds in 8/8
  - Kyren Williams 41+ in 8/8
  - Odunze 39+ rec yds in 8/8
  - Maye 178+ pass yds in 8/8
  - Stevens 4+ kicking pts in 7/7
  - Starks 4+ tackles in 7/8
  - JAX ML against an undrafted rookie QB
- **Pinnacle (`px`) is the baseline now.** `px` came back on every Week 9 response (it was missing on Tuesday). Main lines are de-vigged from Pinnacle, and alt ladders are fit to Pinnacle and DK main lines plus the DK rungs.
- **The model shade is capped at +2.5 points for published `fair`.** The raw log-based shade ran +3-4 points on most low rungs, and last week's sensitivity check said true rates sit a few points under the headline.
- **Weather:** TNF in Baltimore has 75% showers and thunderstorms, so there are no passing, receiving or kicking overs in that game. The only TNF legs are the JAX ML and a BAL safety's tackles, which rain does not hurt (more runs mean more tackles).
- **Injury filter:** every player who is DNP, LP-with-hamstring, in a QB change (PHI Milton, SEA Lock, MIN Murray 50/50, CLE Sanders) or in an unsettled committee is excluded before pricing.

## 2026-11-08 review (Sunday run, ESPN Week 9)
**Record (graded from ESPN, JAX 33 @ BAL 10 final):**
- **Parlays:** 2026-11-03-thu-1 **won**: JAX ML hit, and Malaki Starks 4+ tackles+assists hit with exactly 4.
- **2026-11-03-tue-1:** the JAX ML leg hit. Bryce Young's leg is still pending, so the parlay is not graded yet.
- **Not graded yet:** every other Tue/Thu leg (Sunday and Monday games).
- **Season since the hit-rate switch:** parlays 1-0, legs 3-0 (team 2-0, DEF 1-0).
- **Pick'ems:** 1-0 (JAX at 0.82). The season total is now 10-4.

**Closing-line value:** 1 of 3 graded prices moved toward us.
- Starks went from -505 to -519 (toward us).
- JAX ML went from -500 and -470 to -455 (away from us). The closing move against us came from rain and a small amount of sharp BAL money. JAX still won by 23.

**Lessons:**
- **The approach held up.** The rain-aware TNF build (tackles and the favorite's ML, no passing) did exactly what was intended. Keep it: in rain, use tackles and favorites. In dry weeks, low rungs on volume starters.
- **Concentration risk:** one JAX ML leg sat in two slates. If JAX had lost, both parlays would have died together. From now on I spread legs across games and avoid reusing earlier slates' legs in the same week where an equal-quality alternative exists.
- **Fit artifacts:** a player's ladder fit can produce fake edges. My pooled-dispersion fit first showed rush-yard rungs 4 points *better* than the book, which was a fit artifact. The fix: fit mean and dispersion jointly to the Pinnacle main, the DK main and the DK ladder. After that, every market showed the expected ~2-3 points of book hold. Always run this calibration check before trusting a "fair" number.

## 2026-11-10 review (Tuesday run, ESPN Week 10 slate; Week 9 fully graded)
**Week 9 record (2026-11-03 tue/thu/sun), graded from ESPN box scores**
- **Parlays: 11-1, +$367 on $1,200.** The slates' own fair probabilities expected about -$38, so roughly +$400 of that was luck.
  - Tue: 3-0, +$169 (expected -$4).
  - Thu: 3-0, +$137 (expected -$6).
  - Sun: 5-1, +$62 (expected -$28).
- **Legs: 28-1.** QB 8-0, RB 5-0, WR/TE 4-0, team 4-0, K 3-0, DEF 3-1.
  - The only miss was Kamari Lassiter (CB) 2+ solo tackles at -900; he had 1. That was a fragile market at a price too short to be worth it.
- **Stake tiers:** every parlay was $100 (no tiers yet).
- **Pick'ems: 14-1** at an average stated confidence of about 0.68, against roughly 10.2 expected, so this streak is mostly luck.
  - The miss was NE at 0.61 (GB won 45-27; Love threw for 372). It was a coin-flip-range pick with no foreseeable cause.
  - Season pick'ems: 23-5.
- **CLV:** 24 legs carry a DK closing price (`cl`). 13 of 24 (54%) closed shorter than we bet them, an average of +0.4 implied-probability points (with vig; no publish-time snapshots or Pinnacle closes exist yet).
  - K: 3 of 3, +1.3 pts.
  - WR/TE: 3 of 4, +0.7.
  - QB: 3 of 5, +0.4.
  - RB: 1 of 4, +0.4.
  - DEF: 2 of 4, +0.1.
  - Team: 1 of 4, -0.3.
- **Line history:** `history/legs.csv` was created and seeded with all 66 graded picked legs. No unpicked legs exist yet, because this is the first `odds/` snapshot.
  - Calibration so far:
    - -650 and shorter: 14 of 15 hit (0.93) vs 0.89 implied.
    - -400 to -649: 13 of 13 hit vs 0.83 implied.
    - Longer than -150: 0.47 vs 0.46 implied.
  - No bucket has 60 legs yet, so I made no shading changes.

**Lessons applied this run**
1. **Alt-line model bug caught.** My first kernel-on-spread model priced big buy-downs badly:
   - It had GB +6.5 at 0.88 and Bills alt lines way off. Its fitted "effective spread" for BUF was -14.5 against a market of -7.5.
   - Alt-total unders came out about 5 points too high (TNF Under 50.5 at 0.80 vs a truer 0.76).
   - The fix: fit pooled 2015+ residual distributions to Pinnacle's full alt-spread and alt-total ladders, and correct toward Pinnacle at every posted point.
   - Rule: always compare model output to the Pinnacle ladder points before trusting an alt-line fair.
2. **DK's alt-total unders are priced about 3-6% worse than fair** across games (pooled residual sd about 13.5 on totals). Avoid them unless weather clearly moves the number.
3. **DK favorites' moneylines this week were 3-5 points worse than Pinnacle** (JAX -600 vs 0.81 no-vig, LAR -455 vs 0.785, BUF -485 vs 0.78), so no ML legs this week. Check this gap every week.
4. **Week 9 ran hot.** The -740 to -900 Sunday legs averaged -3% to -7% EV per parlay and still won only on variance. This slate keeps legs at -310 to -620 and every parlay at EV of +1% or better.
5. **Stake tiers start this week:** $150 / $100 / $50. Track whether the $150 tier hits at least its stated P(hit).
6. **Re-poll before pushing.** Between 18:05 and 20:14 UTC, MIN@GB moved from GB -5.5 to -3.5 at both DK and Pinnacle on Vikings QB news, which made my GB +6.5 leg stale, so I replaced it. Always re-pull the lines for every chosen leg near push time and drop any leg the sharp market has moved against.

## 2026-11-12 review (Thursday run, ESPN Week 10)
**Record:** nothing new to grade.
- Week 9 was fully graded on Tuesday: parlays 11-1, +$367; legs 28-1; pick'ems 14-1 (season 23-5).
- The 2026-11-10-tue slate's games start tonight at the earliest, so they aren't graded.
- `history/legs.csv` gained no rows: the only `odds/` snapshot (2026-11-10-tue) has no final games yet.

**Interim line movement on the Tuesday slate (DK at publish → DK Thursday, not CLV):** 3 legs moved toward us, 3 away, 1 flat.
- Toward us: Warren 39.5 (-415 → -505), Maye 199.5 (-503 → -553), Saints +9.5 (-530 → -560).
- Away from us: HOU +2.5 (-310 → -277; Deshaun Watson replaces Shedeur Sanders and both HOU RBs are hurt), J. Williams 24.5 (-620 → -581; Goff questionable), Higgins 39.5 (-660 → -650).
- Flat: SF +2.5.

**Lessons applied / learned this run**
1. **A second alt-spread bug, caught before publishing.**
   - My rebuilt spread model smoothed historical residuals with a Gaussian kernel. That smeared the key-number mass at 3, so DK's +1.5/+2.5 dog-side rungs on 3.5-4.5 favorites looked +3-4% EV (HOU +2.5, CIN +2.5, BAL +2.5).
   - The empirical P(favorite loses by exactly 3 | spread 3.5-5.5) is about 7.7%, and the kernel gave about 2%.
   - Rule: price alt spreads from the *unshifted* distribution of games with similar closing spreads (±1 pt). Never shift or smooth margins across key numbers.
   - After the fix, no alt spread near a key number showed an edge.
2. **Low receiving rungs need a dud-game allowance.**
   - Leave-one-out checks on 2026 logs: WR/TE games clear 15% of the player's average only 90% of the time and 25% only 87%. A gamma fit to the main line says 96% and 91%.
   - The props model now carries a small zero-inflation term (fit at about 3% for receiving yards). That removed the fake +5% EV on 9.5-yard rungs.
   - The legs I used (Lamb 49.5, Olave 39.5, Kelce 19.5) sit at 40-55% of the market mean, where the fit and the empirical rates agree.
3. **Consensus check.** For every chosen prop, DK's price was at or better than the raw median of the other books at the same rung. That is now a standing filter.
4. **Rain on TNF again.** No passing or receiving legs in WAS@NYG. The only TNF leg is the dog's big alt spread (WAS +11.5), which rain helps.

## 2026-11-15 review (Sunday run, ESPN Week 10)
**Record:** only TNF is final (WAS 24 @ NYG 21).
- **Legs:** WAS +11.5 (2026-11-10-thu-2) **hit**: Washington won outright. 1-0 (team). That parlay is still pending on Geno Smith 170+.
- **Parlays:** none fully graded yet. No new profit numbers; Week 9 stays at +$367 (expected -$38).
- **Pick'ems:** NYG at 0.56 **lost**, a coin-flip pick that leaned on the power model against a near-pick'em line. Season: 23-6. I haven't yet tracked calibration by confidence band; it starts next review.
- **CLV:** WAS +11.5 went from -470 to -494 at DK, but `clp` 0.809 is below the publish no-vig of 0.853, so it was -4.4 pts by our measure. As Thursday's swap report noted, most of that gap is a method mismatch (one-sided interpolation at publish vs a two-sided median at close).
  - Running CLV for graded legs with `clp`: 1 leg, 0% positive, -4.4 pts. Too small to read.
- **Moneyline-parlay scorecard:** no Sunday ML bonus has been graded yet.

**Line history (history/legs.csv):**
- Added 2,192 graded rows from the 2026-11-10 tue/thu snapshots for WAS@NYG (202 TD/longest or ungradable rows skipped).
- Unpicked legs in that one game:
  - -400 to -649: 99% hit vs 84% implied (n=96).
  - -650 and shorter: 97% vs 93% (n=217).
  - QB pass-yds and attempts Overs ran well above implied.
- **No shading change.** All of these rows come from a single rain game, so they are one correlated draw, not 60 independent legs. I need several games before the 2-SE rule can mean anything.

**Lessons applied / learned this run**
1. **The pooled "ratio" props model is too wide, and not only for QBs.** It scales a player's stat by his rolling 6-game mean.
   - Pass yds came out 10 pts under the market at low rungs, rec yds 4 pts, rush yds 3.5 pts. A noisy prior mean inflates the spread.
   - I now use only its *relative* signal: model minus market, minus that family's median bias, ×0.3, capped at -3/+1.5 pts.
   - The market baseline is the median of per-book power de-vigs at the exact rung, minus 0.5 pt for alt-ladder hold that the main-line exponent misses.
2. **DK low-rung alt prices often beat the other books' median by 3-5 pts** (Kelce 24.5, Henry 19.5, Flournoy 19.5). That is where the positive-EV legs came from this week, not from model shading.
3. **DK moneylines are 1.5-5 pts worse than Pinnacle for the third straight week** (JAX -700 vs 83.7% no-vig). So: no core ML legs, and the ML bonus can barely clear -10% EV. Out-of-sample situational check (2010-17 vs 2018-25):
   - Big favorites (>75%) beat the line by about 1 pt in both halves.
   - Divisional, rest, bye, road-favorite, cold and wind effects did not replicate.
4. **The 6th core parlay was forced at -2.8% EV and given $50.** If next week's pool is this thin again, publish 5 core parlays instead.
5. **Role filter:** I skipped Kaelon Black 15+ (+2.4% EV) because he is the backup behind CMC with a growing but unsettled role. I skipped Aaron Jones because his carries collapsed to 5 a game.

## 2026-11-17 review (Tuesday run, ESPN Week 11 slate; Week 10 fully graded)
**Week 10 record (2026-11-10 tue/thu/sun), graded from ESPN box scores (nflverse cross-check)**
- **Parlays: 11-6, +$215 on $1,450 staked** (core +$88, bonus +$128). The slates' own fair probabilities expected about +$21 (core +$27, bonus -$7), so roughly +$195 was luck, all of it on Sunday.
  - Tue: 1-2, -$113 (expected +$8). Thu: 1-2, -$89 (expected +$13). **Tue+Thu: 2-4, -$201.**
  - Sun core: 5-0, +$289 (expected +$6). Sun bonus: 2-1, +$128 (expected -$7): sun-6 lost only on Tyler Warren 20+ (1 yd); sun-7 (P 0.46) and the ML bonus sun-8 (P 0.26, +$123) both won.
- **Legs (unique):** Tue/Thu team 3-1 (avg implied 0.79), props 6-4 (avg implied 0.84). Sunday team 10-0 (0.80), props 10-1 (0.83). Counting repeats the owner's tally is Tue/Thu 9-5, Sunday 25-1.
- **Why the losses happened:**
  - Maye 48 pass yds: hurt early in Munich (feared fractured ankle). Not foreseeable; this is the injury risk a 6-day-old prop carries.
  - Warren 15 rush yds: his snap share had been sliding (97% → 58%) and was flagged at publish. Foreseeable; the role-change rule now excludes this kind of back.
  - HOU +2.5: lost by exactly 3 (24-27) to Deshaun Watson's 312 yds. Key-number loss; Watson replaced Sanders after we bet. Partly news risk.
  - Geno Smith 148 (169.5 needed) and Olave 30 (39.5): quiet games; Olave's was variance, Geno's was a low-volume 21-attempt game.
  - Tyler Warren 1 yd (bonus): variance at -800, a fragile low-volume TE rung.
- **Stake tiers (core):** $150: 2-1, +$2 (stated P ~0.69). $100: 4-1, +$149. $50: 1-2, -$64. Too few to change the tiers.
- **Pick'ems: 9-5** (14 games; NYG was already graded) vs 9.3 expected → calibrated. Season **32-10**.
  - By band: ≥0.80: 3-0. 0.60-0.79: 5-2 (exp ~4.6). Near coin flips 0.50-0.58: 1-3 (exp ~2.2; NYG, GB, NO lost — all were the market favorite or the power lean). Running coin-flip tally: Week 10 1-3.
  - Underdog picks: none.
- **Moneyline-parlay scorecard:** sun-8 won (5-0). No pick differed from Pinnacle by more than 3 pts, so nothing to add to the fade/underdog tally yet (0 entries).
- **CLV (28 graded legs with `clp`):** 0 of 28 positive by the `clp` − publish no-vig measure, average -3.3 pts (team -2.1, props -4.2). But DK's own price moved toward us on 18 of 28 (avg +0.3 implied pts). Same method mismatch as before: publish `mkt` came from one-sided ladder fits/interpolation, which runs higher than the two-sided closing median. **Fix this run:** publish `mkt` now blends the ladder fit with a per-book power de-vig at the exact rung (the same family of method the close uses), so next week's CLV should be comparable.
- **Early-week vs Sunday tally (running):** Week 10 Tue/Thu props 6-4 at 0.84 implied (−24 pts), Sunday props 10-1 at 0.83. Only one week; keep counting.

**Line history (history/legs.csv): +33,738 graded rows** (every rung in the three Week 10 snapshots; 433 TD-scorer/longest/void rows skipped; ESPN box scores primary, nflverse fallback for players with no box-score line, snap counts used to grade 0s).
- Deduped across snapshots (20,143 legs) with player-game cluster-robust errors, **short-priced player-prop Overs hit well below DK's implied probability:** -150..-249 56% vs 65%, -250..-399 66% vs 76%, -400..-649 77% vs 83%, -650+ 85% vs 92% (cluster z -2.4 to -3.1). Against the no-vig market the gap is about 3-5 pts.
- Team spreads/totals were much closer to implied (-0.3 to -6 pts, no bucket beyond 2 SE once clustered); alt totals actually ran slightly above.
- Picked legs: 101 graded, hit 73.3% vs fair 72.1% → not overconfident.
- **Change made (rule 0b.4):** prop Over fair probabilities get a **-1.5 pt calibration haircut** (half the measured no-vig gap, because all of it comes from one week of 14 games and game-level shocks aren't fully captured by player clustering). Re-measure next week; move to the full gap if it persists.

**Lessons applied this run**
1. **Consensus de-vig method matters.** Proportional de-vig of other books' two-sided alt rungs ran 3-7 pts below my Pinnacle-anchored model at -400 to -700 prices; a power de-vig closes that to 0-2 pts. Use power de-vig for alt ladders (it allocates more vig to the long side).
2. **Big-dog alt spreads need a total check.** Empirically (2010+), 7.5-10 pt favorites win by 21+ about 17% with totals ≤44 and 18-21% with higher totals. TEN +20.5 (total 54.5) gets only half the power-model shade.
3. **Tuesday pool was thin:** with the haircut, every eligible prop is -1.5% to -3% EV and the best sides are about break-even, so all three parlays clear the floor at 0.971-0.979 and are staked $50. No stake above $50 until props or sides show a real edge.
4. **No leg reuse across parlays this slate**, and every parlay's legs are in different games (concentration lesson from Week 9).

## 2026-11-19 review (Thursday run, ESPN Week 11)
**Record:** nothing new to grade. Week 10 was fully graded on Tuesday (parlays 11-6, +$215; pick'ems 9-5, season 32-10). The 2026-11-17-tue slate's games start tonight (IND@HOU) at the earliest, and `history/legs.csv` gained no rows, because no snapshot in `odds/` has a final game that isn't already graded. No `-news` slates exist yet (the tracking routine logged no bets).

**Tuesday slate, interim line movement (DK at publish → DK 17:40Z Thursday, not CLV):** 2 toward us, 4 away, 1 flat.
- Toward us: Cousins 17.5 completions (-610 → -660), SF +6.5 (-451 → -455, consensus also firmer).
- Away from us: CAR +8.5 (-577 → -472), TEN +20.5 (-506 → -475), PIT +6.5 (-620 → -596), Chase 59.5 (-463 → -451).
- Flat: Chase Brown 49.5 (-497).
- The CAR move came from DK alone. The other books' median implied stayed at about 0.87 throughout, so DK is now about 4.5 pts *cheaper* than the market on that ladder. It is not a sharp move against Carolina.
- Early-week vs Sunday tally: no change (Week 11 not graded).

**Lessons applied / learned this run**
1. **Use the tracking snapshots to tell DK-only moves from market moves.** The 3b check now compares DK's price path with the other books' median at the same rung. A DK price drifting cheaper while the rest of the market holds (CAR +9.5: -630 → -512 vs a steady 0.877 median) counts as a buy signal, not a warning.
2. **Cap the power-model shade at 2.5 prob pts per leg.** Converting a sub-1-pt power shift with the empirical margin density near key numbers (3, 7) can add 4+ pts at some rungs (CAR +6.5 came out at +4.1). Capping it keeps published `fair` within the "trust the market" spirit. The power ratings also compress big spreads (best-fit scale 1.5×), so I scale the model before taking the gap.
3. **Big-spread alt lines need a wider, shifted sample.** The unshifted ±1-pt window has too few games at spreads of 15-16, and the model drifted 10+ pts from the consensus (MIA +21.5). For |spread| ≥ 8 I now use favorite-folded games within ±3 pts, shifted by whole points. That brought the model back within about 2 pts of the consensus.
4. **4b vs the 60% team-leg rule:** a 7-leg Tue/Thu slate can't satisfy both (3 required props leave 4/7 = 57% team legs). Like Tuesday, I keep the variety minimum and use exactly 3 props, one per parlay.
5. **Prop haircut held at -1.5 pts** (no new graded rows to re-measure).
6. **Waiting for Thursday's practice reports paid off.** Mayfield was limited Thursday, Tuten was off to the side, and none of the chosen players were affected. Between 18:05Z and 20:13Z, DK moved CAR +9.5 from -512 to -584 (toward the other books) and JT 9.5 rec yds from -354 to -394, both in our direction. Those legs carry less EV now but already have positive line movement. Track their CLV at close.

## 2026-11-22 review (Sunday run, ESPN Week 11)
**Record:** only TNF is final (IND 3 @ HOU 26).
- **Legs:** Jonathan Taylor 10+ rec yds (2026-11-17-thu-2) **lost**: 4 catches for 6 yards on 5 targets. **Parlay thu-2 lost: -$50** (its JAX +2.5 leg no longer matters). Expected profit at publish was about $0, so this was -$50 of bad luck on one leg.
  - Why: the Colts scored 3 points and Daniel Jones threw for 144. The script we wanted (Indy trailing and checking down) happened, but every RB catch was a short dump-off (long gain 5 yards). Mostly variance on a low-yardage rung. It also shows a news risk the Tue/Thu rules point at: the Colts released Jones the next day.
- **Early-week vs Sunday tally (running):** Week 11 Tue/Thu props so far 0-1 (JT). Week 10 Tue/Thu props 6-4 at 0.84 implied. Sunday props Week 10: 10-1. Keep counting. Tuesday will grade 13 more games.
- **Pick'ems:** HOU (0.86) **won**. Week 11: 1-0. Season: 33-10.
- **CLV:** JT 9.5 went from -394 to -384 at DK. `clp` 0.759 vs publish no-vig 0.794 gives **-3.5 pts**. Running CLV for graded legs with `clp`: 0 of 29 positive, average -3.3 pts. The method mismatch from earlier weeks still explains most of that gap: the publish `mkt` came from one-sided ladder fits. This slate's `mkt` uses the same per-book power de-vig as the close, so these legs will be the first fair test.
- **Moneyline-parlay scorecard:** no Week 11 ML bonus graded yet. Today's ML picks within 3 pts of Pinnacle: BUF, CHI. More than 3 pts off (the power shade): DAL +2.6, JAX +2.5, CIN +2.5. Track whether `cl` moves toward them.
- **News bets (`-news` slates):** none placed this week; the tracker found nothing at the 5-pt (props) / 3-pt (team) thresholds.

**Line history:** +1,917 graded rows for IND@HOU from the 2026-11-17 tue/thu snapshots (447 TD, longest-reception and DNP rows skipped).
- In this one game, short-priced prop Overs hit far below implied (deduped: -250..-399 26% vs 76%, -400..-649 54% vs 84%, -650+ 82% vs 92%). Team markets: -650+ 88% vs 94%.
- That is the same direction as Week 10's 14 games, but it is one 26-3 game, so it is a single correlated draw. **The prop haircut stays at -1.5 pts.** I'll re-measure Tuesday with all 13 Week 11 games, and move to the full measured gap (about -3 pts) if it holds.

**Lessons applied this run**
1. **Watch DK-only drifts vs whole-market moves.** Using the tracking snapshots, I dropped legs where the whole market moved away: Ollie Gordon 40+ (other books' median 0.80 to 0.73), Gibbs 50+ (0.93 to 0.89) and Sutton 10+ (0.92 to 0.89). I kept legs where only DK drifted cheaper while the other books held: Flournoy -600 to -373 (median 0.84 to 0.83), Purdy, Jameson Williams.
2. **Concentration across the week:** no leg identical to an open Tue/Thu leg (Bills -3.5 and Chase Brown 50+ were avoided). The Thu-2 parlay is already lost, so its JAX +2.5 leg adds no exposure to today's Jaguars ML legs.
3. **Weather:** heavy rain and wind in Chicago and light rain at MetLife. No passing, receiving or kicking overs in either game. In those games I used the Bears team-total under, Swift's and Skattebo's rush+rec yards, and Jacksonville sides.
4. **The 60%-team-legs vs 4b conflict again:** 14 core legs, with 2 QB, 2 RB and 2 WR/TE props required. That leaves 8 team legs (57%), exactly one prop per parlay.
5. **Bonus parlays keep at most one leg shorter than -700**, the same as core. That forced me to choose between the Chiefs and Bills MLs for the ML bonus.

## 2026-11-24 review (Tuesday run, ESPN Week 12 slate; Week 11 fully graded)
**Week 11 record (2026-11-17 tue/thu/sun), graded from ESPN box scores (nflverse cross-check)**
- **Parlays: 5-10, -$538 on $1,250 staked.** The slates' own fair probabilities expected about +$8, so this was a -$546 swing. That is far outside one week's noise for these stakes, and the line-history and CLV numbers below say part of it was our pricing, not just luck.
  - Tue: 1-2, -$82 (expected -$4). Thu: 2-1, +$19 (expected +$3). **Tue+Thu: 3-3, -$63.**
  - Sun core: **0-6, -$550** (expected +$9). Sun bonus: 2-1, +$75 (expected $0): sun-7 and sun-8 (5-leg prop/team) won; the ML bonus sun-9 lost on JAX and CIN.
- **Legs (unique):** Tue/Thu team 6-2 (avg implied 0.84), props 3-3 (0.83). Sunday team 7-4 (0.82), props 9-2 (0.82). In the backtest's -150..-500 cost bucket, team legs went 2-7 (0.76 implied) and props 6-11 (0.81).
- **Why the losses happened:**
  - **Upsets and near-misses on sides:** NYG beat JAX 23-18 (JAX ML lost twice, JAX +2.5 lost); WAS beat CIN 22-20 (CIN ML lost twice); TB +9.5 lost by exactly 10 (key number); TEN +20.5 lost by exactly 21; MIN +11.5 lost by 25 (Kyler Murray out, blowout). The ML losses were plain upsets of 0.72-0.75 favorites. The 10 and 21 losses were bad beats, but we chose rungs one point short of a cover in both.
  - **Props:** Chase 31 yds (59.5 needed) and Chase Brown 36 (49.5) in a 22-20 game where Cincinnati scored 20; Flournoy 11 (19.5); Skattebo 48 (49.5, by 2 yards); Jonathan Taylor 6 (9.5). Mostly variance, but Tue/Thu props are now 9-7 over two weeks at about 0.83 implied.
- **Stake tiers (core):** $150: 0-1, -$150. $100: 1-3, -$261. $50: 2-5, -$202. **Two weeks of tiers:** $150 2-2 (-$148, stated P ~0.69), $100 5-4 (-$112), $50 3-7 (-$266). The bigger tiers are not beating their stated P(hit). One more week before the 3-week rule applies; this slate is all $50 anyway.
- **Pick'ems: 9-4** (newest pick before kickoff; HOU from Thursday, the rest from Sunday). Misses: PIT (0.66), LAC (0.61), JAX (0.74), CIN (0.75). Expected about 9.4. **Season 41-14.** Near coin flips (0.50-0.58): CAR 0.58 won → running 2-3. Underdog picks: none.
- **Moneyline-parlay scorecard (running):** sun-9 lost. The three ML picks shaded ~2.5 pts above Pinnacle went 1-2: DAL won (close moved slightly away, -344 → -336); JAX lost (close moved toward us, -255 → -265); CIN lost (flat). Tally: shaded/fade ML picks 1-2; closing moves 1 toward, 1 away, 1 flat. Too early for the 6-8 Sunday rule.
- **CLV (36 graded legs with `clp`, all three Week 11 slates):** 4 of 36 positive, average **-2.7 pts** (team -2.5, props -2.9; Tue -2.3, Thu -3.8, Sun -2.5). DK's own price moved toward us on 23 of 36 (+0.5 implied pts). Last week I blamed a method mismatch and switched the publish `mkt` to a per-book power de-vig. It didn't close the gap. The remaining gap is real: the power de-vig plus model blend ran about 2.5-3 pts above the close's proportional/Pinnacle measure. **Fix this run:** the publish `mkt` now uses exactly the close's method (Pinnacle proportional de-vig when it has both sides, else the median proportional de-vig of the `cs` books excluding DK and BetOnline; Over-only ladders scaled by each book's main-line overround). Next week's CLV is like-for-like.
- **Early-week vs Sunday tally (running):** Tue/Thu parlays W10 2-4 (-$201), W11 3-3 (-$63) → **5-7, -$264**. Tue/Thu props W10 6-4, W11 3-3 → **9-7 at ~0.83 implied** (about 56% hit). Tue/Thu team legs W10 3-1, W11 6-2 → 9-3. Sunday parlays W10 7-1 (+$417), W11 2-7 (-$475). The gap the owner asked about is clearest in Tue/Thu props, so this Tuesday slate uses none (see below). One more week before the 3-week rule; if Tue/Thu props stay this far under implied, they stay out.
- **Leg-cost check (first week):** Week 11 picked legs in the -150..-500 bucket: team 2/7 (0.76 implied, backtest cost -2..-3%), props 6/11 (0.81 implied, backtest cost -7..-9%). Too small to read alone; keep the running tally.
- **News bets:** none placed in Week 11 (the tracker found nothing at its thresholds).

**Line history (history/legs.csv): +28,058 graded rows** for the 12 Week 11 games in the tue/thu/sun snapshots (4,120 TD-scorer/longest rows and 242 ungradable rows, mostly DNPs, skipped).
- Week 11 alone repeated Week 10. Deduped prop Overs hit **60.9% vs 65.4% implied** (-150..-249), **67.3% vs 75.7%** (-250..-399), **78.2% vs 83.2%** (-400..-649), **87.8% vs 92.2%** (-650+). Team legs were 3-5 pts under implied in every bucket (61.2/71.0/78.0/90.8 vs 65.4/75.5/83.1/93.8).
- Weeks 10+11 combined (26 games, 476-622 player-game clusters per prop bucket): prop Overs trail DK implied by 5.7-9.2 pts and the logged no-vig `mkt` by 1.4-6.7 pts. Team legs trail implied by 2.5-4.5 pts and sit within about 2.5 pts of `mkt` (under it at -650 and longer, over it at -650 and shorter). Proportional de-vig of DK's own ladder (about 4.5% overround) lands close to the actual prop hit rates at -400 and shorter, and 2-5 pts high at -150..-399.
- **Picked legs: 137 graded, hit 72.3% vs stated fair 74.8%.** That's 2.5 pts overconfident on 60+ legs, so rule 0b.4 applies.
- **Changes made:** (1) market baseline switched to proportional de-vig (above); (2) prop Over haircut is now -2 pts *below the proportional consensus*, which is about -4 to -5 pts below last week's power baseline; (3) the power-rating shade is halved (cap 1 prob pt on sides) and the empirical-history shade is capped at 25% of its gap and ±1.5 pts; (4) the empirical alt-spread lookup now conditions on the total (±3.5) as well as the spread, because a 47.5-total game's margins are wider than a 40.5's.

**Lessons applied this run**
1. **Honest prices leave almost nothing above break-even on a Tuesday.** With the new baseline, every Tue-eligible prop (QB with no injuries, lead backs, 84%+ snap receivers) priced at -3% to -8% EV, even where DK was 3-4 pts cheaper than the other books. No prop-carrying parlay could reach the 0.97 profit floor. Variety never overrides the floor, so this slate has no props and only the minimum 2 parlays.
2. **Stale power ratings:** the EPA model liked the Rams by 3 more points than the market, but Puka Nacua (MCL surgery, out for the season) played most of those games and Micah Parsons debuts for Green Bay on Wednesday. I set the Rams/Packers power shade to 0. Always check whether a model gap is just news the ratings haven't seen.
3. **Concentration:** no two parlays share a game. Only pairs involving the Rams' or Chiefs' alt spreads cleared the floor, so I split them across the two parlays rather than stacking both in one.
4. **DK moneylines are still 2-7 pts worse than Pinnacle** (DAL -469 vs 0.779 no-vig, CIN -610 vs 0.815) for the fourth straight week. No ML legs.

## 2026-11-26 review (Thursday run, ESPN Week 12)
**Week 12 so far:** only Packers@Rams (Wed) is final. tue-1: Rams +3.5 ✓ (LAR 26-13); Lions +9.5 is in progress. tue-2 pending (KC tonight, CLE Sunday). Pick'ems 1-0 (LAR 0.56), **season 42-14**.
- **CLV:** Rams +3.5 has no `cl`/`clp` stamp (the late-swap routine didn't stamp the Wednesday game), so its CLV is unmeasurable. Lions +9.5: `clp` 0.773 vs publish `mkt` 0.747 = **+2.6 pts**, the first like-for-like reading since the baseline fix, and positive.
- **Line history:** +1,044 graded rows for GB@LAR (2026-11-24-tue snapshot; 235 TD/longest and 47 ungradable rows skipped). Prop Overs ran far under implied (rungs: 41.9/35.5/52.2/75.5% vs 64.9/76.0/83.9/91.7% by bucket), but it's one 26-13 game where LAR ran 32 times with Corum, so every pass/receiving line went under together. No shading change on one correlated game. Picked legs: 138 graded, 72.5% vs 74.8% stated (still ~2.3 pts high; the halved shades from Tuesday stay).

**Lessons applied this run**
1. **Check the QB above a backup's prop.** Kirk Cousins 200+ pass yds was the best QB leg (DK drifting cheaper vs a flat market), but Kyler Murray, Minnesota's starter, is questionable and practicing. If Murray plays, the Cousins leg dies. A backup-starter's prop is a role risk even when the backup himself is healthy; check the injury report for the player above him too.
2. **The whole market moving away is a real warning:** Dolphins +8.5 (other books 0.72 → 0.68 since Tuesday) priced at -2% EV and was passed. Panthers +8.5 (DK-only drift, others flat at 0.765) was kept. Patriots +8.5 (whole market toward NE, 0.805 → 0.833) was in the first build, but DK shortened it to -515 at the final re-poll and left the Chargers +7.5 side 3 pts cheaper than the other books, so the slate took Chargers +7.5. **Re-poll right before pushing; DK's late moves can flip which side of a game is the value.**
3. **Same-game pairs measured, not assumed:** an empirical games.csv test of every alt-spread + alt-total pair found the best same-game combo at P x payout 0.93 after the 20% trim. Cross-game pairs remain the default.
4. **Don't double an open leg:** KC +7.5/8.5 and CLE sides were excluded because Tuesday's KC +9.5 and CLE +3.5 are still open.
5. **Thin board again:** as on Tuesday, only one pair cleared the floor (0.970), and the required second parlay sits at 0.947. With no positive-EV legs on the board, the slate stays at the minimum and $50 stakes.

## 2026-11-29 review (Week 12 Tue/Thu slates)
**Week 12 so far (2026-11-24 tue/thu), graded from ESPN box scores.** Final: GB@LAR, CHI@DET, PHI@DAL, KC@BUF, DEN@PIT. Still open: CLE (Sun night), JAX and LAC (Sun), CAR@TB (Mon).
- **Parlays: 1-1 settled, -$9 on $100** (2 of 4 settled; expected on those two -$3).
  - Tue: tue-1 **won** (Rams +3.5 ✓, Lions +9.5 ✓), +$41 (expected -$1.30). tue-2 is 1/2: KC +9.5 ✓ (lost 13-10); CLE +3.5 tonight. Slate expected -$3.20.
  - Thu: thu-2 **lost** on the PHI-DAL Under 56.5 (39-38, total 77), -$50 (expected -$2.02). thu-1 (CAR +8.5, JAX -7.5) not started. Slate expected -$3.40.
- **Legs: 3-1, all team** (avg implied 0.745). No props on either slate. The one miss: Joe Milton threw for 331 and 3 TDs, Dallas ran 29 times with Javonte Williams and still went over, and the last 15 points came from a blocked-punt TD, two failed-2PT Eagles TDs and a 59-yd FG at 0:02. The total cleared 56.5 by 20 points, so this was not one bad bounce; the read that "Milton plus a short-handed DAL offense means low scoring" was wrong.
- **Pick'ems: 3-2** on the final games (newest pick before kickoff: LAR, CHI from Tue; DAL, BUF, DEN from Thu). Expected about 3.1. Misses: **DAL 0.78** (PHI won 39-38 on the walk-off FG above) and **DEN 0.65** (PIT 27-5: Bo Nix 22/40, 169 yds, 2 INTs including a Ramsey pick-six, 3 turnovers, and a safety in 17 mph wind and rain; Rudolph needed only 15 attempts). **Season 44-16.** Near coin flips (0.50-0.58): LAR 0.56 and CHI 0.54 won → running **4-3**. (BUF's newest pick was 0.59, just outside the band, and won.)
- **CLV:** 2 stamped legs. Lions +9.5 **+2.6 pts** (`clp` 0.773 vs `mkt` 0.747); Chiefs +9.5 **-0.2** (0.729 vs 0.731). Average **+1.2 pts**, the first non-negative week since the publish `mkt` was put on the close's method (Week 11 was -2.7). The Rams +3.5 and the Thanksgiving Under have no `cl`/`clp` (the late-swap routine didn't stamp the Wed/Thu games), so they can't be measured. Two legs prove nothing, but nothing contradicts the fix yet.
- **Early-week vs Sunday tally (running, provisional):** Tue/Thu parlays W10 2-4 (-$201), W11 3-3 (-$63), W12 1-1 so far (-$9) → **6-8, -$273**. Tue/Thu team legs 9-3 → **12-4**. Tue/Thu props unchanged at **9-7** (none used in W12). Sunday Week 12 not graded yet.

**Takeaways**
1. **Alt-spread dogs held up on both Thanksgiving games:** Lions +9.5 and Chiefs +9.5 both covered by 5-6 points with positive or flat CLV. Buy-down dog sides in rain or dome divisional games stay the default team leg.
2. **Don't price a total off the bad QB alone.** The Under was built on "Milton starts, DAL missing Ferguson and Mingo." Milton averaged 10.7 yds/att. A backup or rookie QB lowers the main total, and the market already had that in 49.5; buying 7 points above it adds little when special-teams and late-game scoring can cover the gap. Treat alt-total Unders like alt-spread legs: they need the empirical margin table, not a narrative.
3. **Wind/rain hurt the road QB more than the home backup:** DEN 0.65 lost to a Rudolph-led PIT in 17 mph wind. Weather was in the pick'em note but not in the probability. When the favorite's edge is its QB and the forecast is heavy wind, shade toward the home team before picking.
4. **Stamp `cl`/`clp` on every leg, Wednesday and Thursday games included.** Half of this week's settled legs can't be measured for CLV.

**Lessons applied this run (2026-11-24-sun, published late under a one-time owner override)**
1. **Compressed run.** The scheduled 11:00 UTC run failed on an auth error. The owner waived the 7 AM PT deadline and the 60-minute modeling minimum for this slate only. The run skipped the nflverse downloads, the power-rating model, the games.csv situational model and the line-history (legs.csv) grading; they resume next run. Fair probabilities come from the market baseline only (Pinnacle proportional de-vig, else the median of the `cs` books; prop ladders use a probit fit scaled to the main-line no-vig), with the -2 pt prop haircut and one +1 pt weather shade (49ers +7.5 in rain and wind).
2. **The board was thin again.** No team leg was cheaper at DK than Pinnacle's no-vig price. Only pairs carrying a prop where DK was 2.5-5 pts cheaper than the books (Hubbard, Cousins, Etienne) cleared the 0.97 floor. Result: the 4-parlay minimum, all at $50. No WR/TE leg cleared the floor in any pair (best r 0.954), so 4b WR/TE variety is unmet. Variety never overrides the floor.
3. **The moneyline bonus was omitted.** DK's favorite moneylines were 2-5 pts worse than Pinnacle on every game (r 0.950-0.979). The best 5-team combo was EV -13.8% with no fabricated shades, which fails the -10% guard. That is the fifth straight week DK MLs ran worse than Pinnacle. Flag for the owner: either relax the ML-bonus EV guard or accept skipping it on weeks like this.
4. **Live Pinnacle props are a weak activity check.** No current-season inactive list was reachable except the ATL/MIN and NO/CIN pages. Every chosen player had a live Pinnacle prop, which books pull when a player is ruled out. Use team injury feeds next run; the ESPN team-injury endpoint returned empty bodies today.
5. **Concentration:** 49ers +7.5 appears in 2 core parlays and both bonuses. It was the only team leg with r near 1.0 after the weather shade. Grade whether that concentration cost us.

## 2026-12-01 review (Tuesday run, ESPN Week 13 slate; Week 12 fully graded)
**Week 12 record (2026-11-24 tue/thu/sun), graded from ESPN box scores (nflverse cross-check)**
- **Parlays: 8-2, +$235 on $500 staked.** The slates' own fair probabilities expected about -$13, so roughly +$248 was luck (every parlay was $50 at -1% to -4% EV).
  - Tue: 2-0, +$73 (expected -$3). Thu: 1-1, -$5 (expected -$3). **Tue+Thu: 3-1, +$68.**
  - Sun core: 4-0, +$115 (expected -$4). Sun bonus: 1-1, +$52 (expected -$3). sun-5 (P 0.32) won. sun-6 lost only on Chargers +10.5 (NE won by 25). There was no ML bonus (omitted on the -10% EV guard).
- **Legs (unique):** Tue/Thu team 6-2 (avg implied ~0.74), no props. Sunday team 3-1 (~0.79), props 4-0 (~0.79). The two team misses were the Chargers (+7.5 Thu, +10.5 Sun, lost by 25) and the PHI-DAL Under 56.5 (77 points).
- **Why the losses happened:** The Chargers game was a concentration error. LAC sides sat in two slates, and Herbert left early in a 35-10 blowout (he is now in the concussion protocol), so both legs died together. The Thanksgiving Under is in the 2026-11-29 review.
- **Pick'ems: 11-5** (expected 10.9; newest pick before kickoff). Misses: DAL 0.78 (lost 38-39), DEN 0.65 (lost 5-27), SEA 0.53 (lost 17-20), CLE 0.69 (lost 13-16; Watson hurt late), TB 0.61 (lost 20-38). **Season 52-19.** Near coin flips: LAR 0.56 won, CHI 0.54 won, SEA 0.53 lost → week 2-1, running **4-4**. Underdog picks: none (every pick was the Pinnacle favorite).
- **Stake tiers:** every Week 12 parlay was $50 (8-2, +$235). **The 3-week rule is now due.** The $150 tier went 2-2 (-$148) against a stated P(hit) of about 0.69, and nothing has been staked above $100 since Week 11. The bigger tiers did not beat their stated P(hit), so the spread shrinks toward flat: $100 is the ceiling until a parlay shows EV ≥ +2% on honest prices.
- **Moneyline-parlay scorecard:** no Week 12 entry (the ML bonus was omitted). The running tally is unchanged: shaded/fade ML picks 1-2.
- **CLV (14 unique Week 12 legs with `clp`):** 3 of 14 positive, average **-1.8 pts** (team -0.9 over 10 legs, props -4.0 over 4). Tue legs +0.8 (Lions +2.6, Chiefs -0.2, Browns -0.1). Thu legs -3.9 (Chargers -6.5, Jaguars -2.8, Panthers -2.5). Sunday legs -2.5; those props' `mkt` came from the compressed run's probit fit, which overstates the publish baseline. Team legs priced on the close's method are close to flat (-0.9). Props still close against us.
- **Early-week vs Sunday (3 weeks, the owner's checkpoint):**
  - Tue/Thu parlays: W10 2-4 (-$201), W11 3-3 (-$63), W12 3-1 (+$68) → **8-8, -$196**.
  - Tue/Thu team legs: **15-5**. Tue/Thu props: **9-7** at ~0.83 implied (56%), none since Week 11.
  - Sunday props: W10 10-1, W11 9-2, W12 4-0 → **23-3**.
  - The Tue/Thu prop gap held for 3 weeks while Sunday props held up, so per the owner's rule **Tue/Thu props stay cut**. They are used only if one clears the floor on honest prices, which none has since Week 11. Money moves to Sunday by keeping Tue/Thu at the 2-parlay minimum and $50.
- **Leg-cost check (-150..-500 bucket, picked legs):** Week 12 team legs 9-3 (~0.76 implied), props 4-0 (~0.79). Running (Weeks 11-12): team **11-8** (58% vs ~0.76 implied), props **10-5** (67% vs ~0.81). Too few legs for the 60-leg rule.
- **News bets:** none placed in Week 12 (the tracker found nothing at its thresholds).

**Line history (history/legs.csv): +33,948 graded rows** for the 16 Week 12 games across the tue/thu/sun snapshots (3,034 TD-scorer/longest rows and 572 ungradable rows, mostly DNPs such as Purdy and Rodgers, skipped). Players with snaps but no stat line now grade as 0 (nflverse snap counts).
- **Weeks 10-12 deduped** (56k rows, 43 games):
  - Prop Overs hit **83.2 / 75.6 / 65.6 / 56.6%** by bucket (-650+ / -400..-649 / -250..-399 / -150..-249). That's against DK implied 92.3 / 83.3 / 75.8 / 65.3 and logged no-vig `mkt` 87.2 / 80.4 / 72.7 / 64.0 (800+ player-game clusters per bucket).
  - Prop Overs trail the no-vig market by **4-7 pts in every bucket**, for the third straight week, well beyond 2 SE.
  - Team legs hit 91.1 / 78.8 / 71.2 / 61.4% vs `mkt` 89.7 / 79.3 / 71.8 / 62.7: within about 1.5 pts, no bucket beyond 2 SE.
- **Picked legs: 153 graded, hit 73.2% vs stated fair 74.9%** (1.7 pts overconfident, down from 2.5). Since the hit-rate switch (Week 9 on): 115 legs, 81.7% vs 82.2%.
- **Changes made (rule 0b.4):** the prop Over haircut goes from -2 to **-4 pts below the proportional consensus** (the measured gap is 4-7 pts; -4 keeps the total shade inside the 6-pt limit). There is no change for team legs. legs.csv is now 17.7 MB, so **start history/legs-2.csv next run** (20 MB cap).

**Lessons applied this run**
1. **Don't repeat a side across the week's slates.** The Chargers sat in Thu and Sun parlays and one 25-point loss killed both. This week no game appears in both parlays, and Thursday/Sunday must not re-use ARI, DET, DAL or the KC team total.
2. **QB news explains the power model's biggest gaps.** NE (Maye out), MIA (Willis IR), CLE (Watson out), LAC (Herbert concussion), NO (Shough), SF (Purdy) and CIN (Burrow). The power shade is zeroed for NE/MIA and halved again for the QB-question teams. Raw gaps of 5-7 pts (JAX@CHI, CAR@MIN) get the usual capped ~1-pt treatment and nothing more.
3. **The board was thin again.** The best team leg was -0.4% EV at DK (Cardinals +10.5). Only pairs using it cleared 0.97, so this slate has the 2-parlay minimum, no 3-leg parlay and no props. 4b variety is unmet on purpose.

## 2026-12-03 review (Thursday run, ESPN Week 13)
**Week 13 so far:** no game is final (KC@LAR kicks off tonight). The record, CLV and line history are unchanged from the 2026-12-01 review, and no legs.csv rows were added. The next graded rows go to history/legs-2.csv (legs.csv is at 17.7 MB).

**Lessons applied this run**
1. **Check every team's current QB before trusting a power shade.** Pittsburgh's EPA rating was built mostly on Rodgers games, but Rudolph started Week 12 and starts again. With PIT's shade on, PIT +6.5 / Rams +8.5 was the only pair clearing 0.97 (0.971). With it zeroed, nothing clears. PIT joins NE, MIA, NO and ARI in the zero list. Re-check the weekly-stats QB column every run; it is how this was caught.
2. **Concentration across slates, measured:** Rams +8.5 (Thu) and KC TT Under 31.5 (Tue) both lose in a KC rout. In games.csv at -1.5/43.5, both lose together 7.8% of the time, against 2.9% if independent. I kept the Rams leg (tonight's game, whole-market move toward it, DK cheapest), but it is disclosed. Grade whether the overlap cost us.
3. **The market moving away is a warning even when DK lags:** Texans +8.5 has the other books 0.887 → 0.862 since Monday with no single headline (Hunter doubtful, HOU skill players limited), and DK looks "cheap" (cg +2.3) only because it hasn't followed. It is kept at $50 and flagged. Track whether DK-lag legs like this close against us.
4. **Thin-baseline props are not edges:** the only positive-EV props (Rudolph, Stroud and Williams completions; Lawrence yards) rest on 1-2 books with 6-17 pt gaps and sit in rain games. Require at least 3 books before treating a prop gap as real.
5. **The board was thin for the fourth straight early-week slate:** the best pair was 0.960. This is the 2-parlay minimum at $50, with no props and no 3-leg parlay. The Tue/Thu tally continues in the next full review.

## 2026-12-06 review (Sunday run, ESPN Week 13)
**Week 13 so far:** only KC@LAR (Thu) is final: **Chiefs 17, Rams 10** (Mahomes 315 yds, 0 TD, 2 INT; Stafford 14/22 for 126 yds and 3 sacks; Corum 19-107).
- **Legs: 2-0, both team legs.** Rams +8.5 (thu-2) won (lost by 7). KC team total Under 31.5 (tue-2) won (17). No parlay is settled yet: thu-2 still needs the 49ers ML today, and tue-2 needs Cowboys +11.5 on Monday.
- **Pick'ems: 1-0.** KC at 0.52 (the newest pick, from Thursday) won. That was a near coin flip, so that row is now **5-4**. **Season 53-19.**
- **CLV (both legs stamped):** Rams +8.5 **+0.8 pts** (`clp` 0.774 vs publish `mkt` 0.766). KC TT U31.5 **+1.4** (0.849 vs 0.835). Since the publish `mkt` moved to the close's method, team legs read Lions +2.6, Chiefs -0.2, Browns -0.1, then the Thu legs -6.5/-2.8/-2.5 and now +0.8/+1.4. Team-leg CLV is close to flat.
- **Line history:** history/legs.csv is at 17.7 MB, so per the last review new rows go to **history/legs-2.csv** (same header). It has +2,310 graded rows for KC@LAR from the tue/thu snapshots (949 + 1,361); 453 rows were skipped (258 TD-scorer, 195 longest). In the deduped rows, every bucket hit below both implied and `mkt`: prop Overs 61/65/64/80% vs `mkt` 67/73/79/87%, team legs 56/65/76/85% vs 64/72/79/88%. That's one 27-point game, so there is no shading change. The -4 pt prop Over haircut stays.
- **Moneyline-parlay scorecard:** no entry. The ML bonus was omitted again (see below). The running tally is unchanged (shaded/fade ML picks 1-2).
- **News bets:** none placed this week. The tracker logged 17 events from Dec 4 to Dec 6 01:40Z, and none reached its 5-pt (props) / 3-pt (team) threshold.

**Lessons applied this run**
1. **A history window must not loosen the total when it widens for a rare spread.** For a 17-point spread (MIA@DEN), the widened window had pulled in totals up to about 44, so it showed 0.89 for Over 29.5 against a 0.76 market. Measured on a total-only window, the true figure is 0.68. Fix: when the sample is thin, only the spread window widens. Alt totals now use a total-only window (±1.5). Without the fix, MIA@DEN Over 29.5 and PHI TT Over 15.5 would have made the slate on a fake +1.5 shade.
2. **The sensitivity sweep can veto a leg.** CAR +14.5 cleared the floor only through a +1.3 pt power shade. History at -7/44.5 sat 3-8 pts below the market in all 12 windows (0.65-0.70 vs 0.737), so it was replaced.
3. **Whole-market weather moves are the best signals on a thin board.**
   - The JAX@CHI and WAS@TEN Unders at 48.5-49.5 moved from about -110 to -265 at every book as the rain and wind forecasts firmed.
   - The WAS@TEN Under made the slate. JAX@CHI U49.5 shortened again to -295 at the 13:05Z re-poll, which took it below the floor, so it was dropped.
   - Re-poll before pushing: one late DK move flipped which legs pair above 0.97.
4. **Concentration (disclosed):** GB TT Under 31.5 sits in 3 of the 4 parlays, and PIT +9.5/+10.5 and WAS +3.5 in 2 each; WAS@TEN appears in 3 parlays. GB and PIT were the only legs within about 1.5% of break-even, and every pair without GB or PIT falls under 0.97. One GB 32+ outing would sink three parlays. Grade whether this cost us.
5. **Open Tue/Thu legs:** I took no same-direction side on HOU, JAX, SF, ARI, DET or DAL (all open from Tue/Thu). PIT +9.5/+10.5 against the open HOU +8.5 is a middle, not a double: all of them win unless either team wins by 9-11+.
6. **The bonus parlays were omitted for the second straight Sunday.**
   - The best 5-leg prop/team build was -10.4% EV against the -6% guard. Props at honest prices (with the -4 pt haircut) run -3% to -7% EV each.
   - The best 5-favorite moneyline build was about -24% against the -10% guard. DK favorite MLs run 1-5 pts worse than Pinnacle, and the situational model found no factor that beats the close out of sample.
   - **Flag for the owner:** as written, these guards will block the bonuses almost every week. Either loosen the guards or accept the skip.

## 2026-12-08 review (Tuesday run, ESPN Week 14)
**Week 13 final:**
- **Parlays: 2-6, -$238.30**, against **-$13.20 expected** by our own fair probabilities.
  - Tue: 1-1 (+$28.77 / -$50).
  - Thu: 1-1 (+$32.93 / -$50).
  - Sun: **0-4 (-$200)**.
- **Legs: 9-4, all team legs** (69% against about 78% implied).
  - Misses: GB TT Under 31.5 (GB scored 33), DAL +11.5 (lost by 26), JAX +8.5 (lost by 18), WAS +3.5 (lost by 7).
  - None of the four was a news miss. GB's 17-point 3rd quarter was variance, but a foreseeable concentration: one leg sat in 3 of the 4 Sunday parlays and cost $150 alone.
- **Pick'ems: 9-5** (KC, MIN, DET, DEN, CHI, TB, SEA, SF and GB won), against 10.2 expected.
  - Misses: PHI 0.65 (by 1), CIN 0.73 (CLE won 27-10), BUF 0.77 (by 2), WAS 0.65 (rain game), HOU 0.54.
  - Season **61-24**. Near-coin-flip row **5-5**.
- **CLV (13 unique legs):** 7 positive, average **+0.35 pts**.
  - Tue legs +1.4/+1.8/+1.6/+1.4 (all positive).
  - Thu -0.3/-1.2/+0.8/+2.3.
  - Sun -3.5/+0.4/+0.1/-0.1/-0.1.
  - Team-leg CLV stays roughly flat to slightly positive, so the losses were variance plus concentration, not bad numbers.
- **Early-week vs Sunday:**
  - Tue/Thu parlays W10-13: **10-10, -$184**.
  - Tue/Thu team legs: W13 6-2, running **21-7**.
  - Tue/Thu props: none since Week 11 (cut).
  - Sunday W13: 0-4 (-$200); Sunday legs 3-2.
- **Stake tiers:** everything was at $50 again, so there is no tier data.
- **Leg-cost check (-150..-500 bucket, picked legs):** W13 team legs 8-4 (about 0.78 implied). Running (W11-13): team **19-12** (61% vs about 0.77 implied), props 10-5. Still under 60 legs.
- **Moneyline-parlay scorecard / bonus parlays:** none placed (omitted again on Sunday).
- **News bets:** none placed in Week 13.

**Line history:**
- +29,368 rows for the 12 Sun/Mon Week 13 games went to history/legs-2.csv (6,890 TD/longest rows and 212 DNP rows skipped).
- Weeks 10-13 deduped:
  - Prop Overs 83.8 / 75.1 / 66.2 / 58.2% by bucket (-650+ / -400s / -250s / -150s), against implied 92.3 / 83.3 / 75.7 / 65.2: still 4-7 pts under the no-vig market. **Keep the -4 pt Over haircut.**
  - Team legs 91.3 / 78.8 / 72.6 / 60.4%, against implied 94.6 / 83.2 / 75.7 / 65.5, and within about 1 pt of the logged no-vig `mkt` in the -250..-649 buckets. No team shade.
- **Picked legs: 166 graded, 72.9% hit vs 75.1% stated fair (2.2 pts overconfident**, up from 1.7). **Change:** all model shading (history + power) is now halved before it is added to the market.

**Lessons applied this run**
1. **Concentration cost the most money last week.** One leg in three parlays turned one 33-point game into -$150. Rule from now on: **no leg (or same-game same-direction leg) in more than 2 parlays of a slate**, and prefer pairs that share no game at all, even at about 0.5% less EV.
2. **The DK-lag pattern (DK drifting cheaper while the other books move the other way) went 0-1 on CLV and results** (GB TT U -3.5 CLV, lost). This week the analogous BUF TT Under 31.5 was passed. GB +11.5 shows the same DK-lag, but it is a spread where history agrees; it is disclosed, so grade it.
3. **Tuesday legs have beaten the close 6 of the last 8 times** (W13 all four positive). The early team number holds value, and the Tuesday losses were variance (DAL by 26), so keep the Tuesday process.
4. **The board was thin for the fifth straight early-week slate.** One pair cleared the floor (0.972), and the second is the 2-parlay minimum at 0.965. Both are $50, with no props.

## 2026-12-10 review (Thursday run, ESPN Week 14)
**Week 14 so far:** no game is final (MIN@NE kicks off tonight). The record, CLV and line history are unchanged from the 2026-12-08 review, and no rows were added to history/legs-2.csv.

**Lessons applied this run**
1. **Hedge, don't stack, when two parlays share a game.** Both HOU@WAS sides (Commanders +11.5, Texans +8.5) are among the best legs on a thin board. They sit in different parlays, and their failure cases (a Houston rout vs a Washington rout) can't both happen. Sharing a game is fine when the legs point in opposite directions; the Week 13 problem was the same leg in 3 parlays.
2. **Market direction decides between equal-EV legs.** On the HOU@WAS ladder, the other books firmed toward Houston (+8.5: 0.889 → 0.895; Pinnacle +3.5 -297 → -313) while DK stood still. The Commanders side is a DK-only drift with the others flat. Both are kept, and both are logged, so the close will tell whether "others firming, DK static" beats "DK drifting, others flat."
3. **Check snap share before trusting a big DK discount on a prop.** Xavier Restrepo's 10+/20+ yards were 7 pts cheaper at DK than at 4 books, the biggest prop gap on the board, but he played 6-52% of snaps over the last 4 games. The discount is pricing role uncertainty, not a mistake.
4. **Exclude Tuesday's games by home team, not by the team name in the leg.** A first-pass filter keyed on "Kansas City Chiefs" missed KC@CIN, because Cincinnati is the home team, and KC sides showed up in the search. The filter now uses the home team.
5. **The board was thin for the sixth straight early-week slate** (best pair 0.962, best pair meeting the 0.58 target 0.957). Both parlays are $50, and both are under the floor at about 0.954.

## 2026-12-13 review (Sunday run, ESPN Week 14)
**Week 14 so far:** only MIN@NE (Thu) is final: **Vikings 10, Patriots 9** (Cousins 266 yds on 38 attempts; DeVito 163 on 33).
- **Parlays and legs:** none of the Tue/Thu legs were in that game, so nothing is settled. Open: tue-1 (Chiefs +10.5, Jaguars ML), tue-2 (Browns +3.5, Packers +11.5), thu-1 (Buccaneers +10.5, Commanders +11.5), thu-2 (Texans +8.5, Panthers ML).
- **Pick'ems: 1-0.** MIN at 0.67 (Thursday's pick, the newest before kickoff) won by 1. **Season 62-24.** The near-coin-flip row stays 5-5.
- **Interim line movement on the open Tue/Thu legs (DK at publish → DK this morning, not CLV):** toward us: Chiefs +10.5 (-720 → -910), Jaguars ML (-253 → -302), Buccaneers +10.5 (-401 → -415), Packers +11.5 (-413 → -453), Panthers ML (-245 → -257). Flat: Commanders +11.5. Away: Texans +8.5 (-630 → -589) and **Browns +3.5 (-391 → -298; no-vig 0.780 → 0.736)** after Quinshon Judkins was ruled out (concussion) on Thursday. That is the news risk the Tue/Thu rules exist for, on a team leg this time.
- **CLV:** no new stamped legs. **News bets:** none placed in Week 14.

**Line history:** +2,036 graded rows for MIN@NE from the 2026-12-08 tue/thu snapshots went to history/legs-2.csv (434 TD/longest/ungradable rows skipped; halves graded from nflverse play-by-play quarter scores).
- In this one 10-9 game, team legs hit far under implied (-650+ 76% vs 94%, -400s 68% vs 84%; every Over and every big favorite-side rung lost). Prop Overs ran about 1-6 pts under implied, in line with the running -4 pt haircut. One correlated low-scoring game, so no shading change.
- **Prop Unders checked for the first time** (Weeks 10-13, deduped): 0.50-0.65 no-vig Unders hit 52.6% against a 52.8% market (846 rungs, 332 player-games). The Over haircut does not mirror onto Unders; Unders are priced at the no-vig market with no bonus.

**Lessons applied this run**
1. **A whole-market move with DK lagging is the cleanest prop edge on a thin board.** Kenyon Sadiq Under 2.5 receptions: Pinnacle went -194 → -223 and five other books sit at -190 to -200, while DK is still -178. Priced at Pinnacle's no-vig (no model shade), it is the only leg on the board above +1% EV, and it carries the two parlays that clear the floor. It is capped at 2 parlays. Grade whether "sharp book moved, DK didn't" legs beat their fair.
2. **Open Tue/Thu exposure now covers 7 of 14 Sunday games** (CLE, KC, JAX, GB, TB, HOU/WAS, CAR). Same-direction sides there were excluded; opposite sides (Ravens +8.5 vs Buccaneers +10.5, Bills +3.5 vs Packers +11.5) were allowed because they form middles. The best team leg on the board (Browns +3.5, -0.9% EV) was passed for this reason. Two early-week slates that both lean on many games leave Sunday with a thinner pool.
3. **Rain filter extended to team-total Overs** (Seahawks TT Over 17.5 was in the first pair list for a 47F light-rain game).
4. **Bonus parlays omitted for the third straight Sunday** (best 5-leg prop/team build -7.5% vs the -6% guard; best moneyline build -10.25% vs -10%, with P(hit) only 0.08-0.13 against the 0.22 aim). The owner has not changed the guards, so the skip stands.

## 2026-12-15 review (Tuesday run, ESPN Week 15 slate; Week 14 fully graded)
**Week 14 record (2026-12-08 tue/thu/sun), graded from ESPN box scores (nflverse cross-check: 245 receiving lines, 0 mismatches)**
- **Parlays: 7-1, +$149.41 on $400**, against **-$12.99 expected** by our own fair probabilities. So about +$162 was luck.
  - Tue: 2-0, +$57.44 (expected -$3.08). Thu: 2-0, +$61.70 (expected -$4.54). **Tue+Thu: 4-0, +$119.14.**
  - Sun core: 3-1, +$30.27 (expected -$5.37). sun-3 lost on Eagles +3.5 (IND won 27-0). No bonus parlays (omitted).
- **Legs (unique): 12-1.** Tue/Thu team 8-0 (avg implied ~0.79). Sunday team 3-1, props 1-0 (Sadiq U2.5 receptions: 2).
  - The one miss, Eagles +3.5, was not close: PHI was shut out at home with Milton/McKee splitting snaps. The QB note was in the price; no foreseeable edge was missed.
  - Bad-beat watch: Chiefs +10.5 covered by exactly half a point (lost by 10), Packers +11.5 and Texans +8.5 both lost by 3, Ravens +8.5 lost by 1. Big buy-downs did their job.
- **Pick'ems: 10-5** (expected 10.0). Misses: BAL 0.56 (lost by 1), KC 0.57, HOU 0.60, PHI 0.59, LV 0.61. **Season 71-29.** Near coin flips (0.50-0.58): BAL L, KC L, BUF W → week 1-2, running **6-7**. Underdog picks: none. The near-coin-flip row is now at 46% over 13 picks, against about 55% stated: consistent with the backtest (50-60% favorites win about their rate), too few to act on.
- **CLV (13 unique legs, `clp` vs publish `mkt`):** 5 positive, 2 flat, 6 negative, average **-0.5 pts**. Tue legs -1.9 (Browns -3.7 after Judkins was ruled out, Chiefs -1.6, Jaguars -1.2, Packers -1.0); Thu +0.2; Sun +0.1. Team-leg CLV since the method fix stays near zero.
- **Early-week vs Sunday (running):** Tue/Thu parlays W10-14 **14-10, -$64.86**. Tue/Thu team legs **29-7** (81% vs ~0.78 implied). Tue/Thu props: none since Week 11 (cut). Sunday W14 core 3-1 (+$30.27); Sunday props 1-0.
- **Leg-cost check (-150..-500 bucket, picked legs):** W14 team 6-1, props 1-0. Running (W11-14): team **25-13** (66% vs ~0.77 implied), props **11-5**. Team legs are 38 of the 60 needed for the rule.
- **Stake tiers:** all $50 again; no tier data. **ML scorecard / bonus parlays:** none placed. **News bets:** none placed in Week 14 (no event reached the thresholds).

**Line history:** +32,899 graded rows for the 15 Sun/Mon Week 14 games (tue/thu/sun snapshots) went to history/legs-2.csv (7,034 TD/longest rows and 416 ungradable rows skipped).
- Week 14 alone: prop Overs hit 89.1 / 85.5 / 76.5 / 66.7% by bucket (-650+ / -400s / -250s / -150s) against DK implied 92.4 / 83.4 / 75.6 / 65.1. That is the first week the prop Overs ran at or above implied in three of four buckets. Team legs 87.9 / 77.7 / 69.2 / 64.3% vs implied 93.8 / 83.2 / 75.7 / 65.5 (one shoot-out week: CAR 52, TB 33, BUF 40).
- Weeks 10-14 deduped: prop Overs 84.9 / 77.1 / 68.2 / 59.8% vs implied 92.3 / 83.3 / 75.7 / 65.2: still 5-7 pts under implied. **The -4 pt Over haircut stays.** Team legs 90.5 / 78.4 / 71.9 / 60.9% vs implied 94.5 / 83.2 / 75.6 / 65.5, within about 1 pt of logged `mkt` in the -250..-649 buckets: no team shade.
- **Picked legs: 179 graded, 74.3% hit vs 75.3% stated fair** (1.0 pt overconfident, down from 2.2). The halved model shading stays.

**Lessons applied this run**
1. **DK's alt-spread discount finally cleared the floor on a Tuesday.** On all four chosen legs DK is the cheapest of 4-7 books by 2.2-3.7 pts at the exact rung, and both parlays reach 0.976. It came from the same place as the Week 13-14 Tuesday wins: buy-down dog/short-favorite sides at the cheapest book, not from model edges (every shade is under 1.2 pts).
2. **Market moves checked leg by leg (3b).** Since Sunday the whole market moved half a point toward CIN (3 → 3.5), MIN (3 → 3.5/4) and BAL (PIT -3 → -2.5), and 3 points toward IND (TEN -2 → IND -1 at Pinnacle). Each move has a named reason (Lloyd out, three DET tackles out, Rudolph vs Brissett with a wind/snow forecast, Indy's 27-0 win). The chosen alt rungs are 5-10 pts beyond the moved main lines, the history sweep agrees with or beats the market in every window, and DK is still the cheapest book. Colts +8.5 is the only leg where the market moved toward us; grade whether the "moved away by half a point, alt still cheap" legs close against us.
3. **One leg shorter than -700 (Steelers +12.5 -940) was taken for hit rate.** It ties Steelers +9.5 on EV (0.9764 vs 0.9762) but raises P(hit) from 0.582 to 0.614. Low total (39), a weather-suppressed game and a 2.5-pt spread make a 13+ Ravens win rare (history 86-91%). Track whether the -700+ leg rule should allow this "equal EV, higher P" case.
4. **No game is shared between the two parlays**, and no leg touches Thursday's or Saturday's games, so Thursday's slate keeps SF@LAC, SEA@PHI and CHI@BUF fully open.

## 2026-12-17 review (Thursday run, ESPN Week 15)
**Week 15 so far:** no game is final (SF@LAC kicks off tonight). The record, CLV, line history and running tallies are unchanged from the 2026-12-15 review, and no rows were added to history/legs-2.csv. News bets: none placed.

**Tuesday slate, interim line movement (DK at publish → DK now, not CLV):** 1 toward us, 2 flat, 2 away.
- Toward us: Colts +8.5 (-427 → -454).
- Flat: Steelers +12.5 (-880 → -800 at DK, no-vig flat at 0.881), so it is flat on the market.
- Away: Panthers +8.5 (consensus 0.680 → 0.668) and Lions +10.5 (Pinnacle no-vig 0.736 → 0.699). Detroit lost two OTs, and the market moved to MIN -4.5.

**Lessons applied this run**
1. **The sensitivity sweep vetoed the best-EV leg again.** 49ers -3.5 (-302) was the board's best team leg (-0.8% EV, Pinnacle-priced). games.csv puts 10-point favorites (~50 total) winning by 4+ at 60-69% in all 22 windows, against a 75% market. Pinnacle prices short buy-downs on big favorites richer than history does. This is the second time the sweep has caught a big-spread rung (CAR +14.5 on 12-06). Keep running the sweep on every finalist, not just the shaded ones.
2. **Use the floor-clearing pair to maximize P, not EV.** Ravens +9.5 (0.972, P 0.548) beat Ravens +8.5 (0.977, P 0.541). This follows the rule: maximize joint hit probability while clearing the floor.
3. **Second parlay: prefer the target-meeting disjoint pair over a shared-leg pair with better EV.** Giants +3.5 / Packers TT o18.5 (0.953, P 0.611) was chosen over Bears/Giants or Ravens/Giants (0.966, P 0.52-0.53). The others would put one Bears or Ravens loss on both parlays. Grade whether giving up about 1.3 pts of EV for game-disjointness and +8 pts of P pays off over time.
4. **Hedging an open Tuesday side is allowed and used.** Ravens +9.5 against Tuesday's Steelers +12.5 can't lose together (one needs a PIT win by 10+, the other a BAL win by 13+).
5. **The board was thin again** (Tuesday had two pairs above the floor): one pair clears the floor (0.972), and the second is the 2-parlay minimum. Both are $50, with no props and no 3-leg parlay.

## 2026-12-20 review (Sunday run, ESPN Week 15)
**Week 15 so far:** three games are final: SF 31 @ LAC 21 (Thu), SEA 25 @ PHI 17 (Sat), CHI 28 @ BUF 34 (Sat). Graded from ESPN box scores; nflverse cross-check found 137 stat lines and 0 mismatches.
- **Legs: 1-0, a team leg.** Bears +9.5 (thu-1) won: Chicago lost by 6. No parlay is settled yet. thu-1 still needs Ravens +9.5 today.
- **Pick'ems: 3-0.** SF 0.81, SEA 0.83 and BUF 0.60 won (the Thursday picks, newest before kickoff). **Season 74-29.** No near coin flips, so that row stays **6-7**. Underdog picks: none.
- **CLV:** Bears +9.5 closed at **-2.3 pts** (`clp` 0.708 vs publish `mkt` 0.731). The market moved toward Buffalo through the week while Chicago's secondary injuries piled up. The leg still won by 3.5 points of cushion.
- **Interim moves on the open Tue/Thu legs (DK at publish → DK this morning, not CLV):**
  - Toward us: Ravens +9.5 (-307 → -324), Steelers +12.5 (-880 → -920), Panthers +8.5 (-229 → -247), Packers TT o18.5 (-700 → -900, Willis back for MIA).
  - Flat: Giants +3.5 (-274 → -272).
  - Away: Colts +8.5 (-427 → -393) and Lions +10.5 (-290 → -261; Pinnacle no-vig 0.736 → 0.710).
- **News bets:** none placed this week. **Stake tiers / ML scorecard / bonus parlays:** no new data.

**Line history:** +5,631 graded rows for the three final games (from the 2026-12-15 tue/thu snapshots) went to history/legs-2.csv. 1,278 TD/longest/ungradable rows and 23 DNP rows were skipped.
- These were three high-scoring games (52, 42 and 62 points) with favorites covering. Team rungs at -150 or shorter hit 80-100% against 65-94% implied, and prop Overs hit 69.9 / 80.0 / 91.5 / 96.6% (-150s / -250s / -400s / -650+) against implied 65.5 / 75.7 / 83.5 / 92.1.
- That is one correlated script in three games, so there is **no shading change**: the -4 pt prop Over haircut and the halved model shading both stay.
- **Picked legs: 180 graded, 74.4% hit vs about 75.3% stated fair.**

**Lessons applied this run**
1. **Hedge open early-week legs; never double them.** Seven Tue/Thu legs are still open in 6 of the 13 Sun/Mon games. BAL@PIT is excluded outright, because both sides are already open. In CIN@CAR, CLE@NYG, MIA@GB, IND@TEN and DET@MIN only the opposite side was allowed. Two legs on this slate are such middles: Titans +8.5 against Tuesday's Colts +8.5, and Vikings +9.5 against Tuesday's Lions +10.5. Neither pair can lose together.
2. **A leg the market moved away from needs a reason, and an equal leg wins the tie.** Two totals were passed on this rule:
   - Saints@Bucs Over 36.5 (consensus 0.744 → 0.68 after Shough and Irving were ruled out) was in the third-best pair at 0.948.
   - Jets@Cardinals Over 36.5 (0.733 → 0.69 after Slovis was named the starter) was in a 0.941 pair.
   The replacements are pairs the market moved toward or held: Broncos ML (Pinnacle 0.70 → 0.72) with Vikings +7.5, and Commanders ML with Vikings +9.5. They cost about 0.6 pts of EV.
   The Jets alt spreads had also moved toward us all week, but DK repriced them at the 12:03Z re-poll (+4.5 -457 → -620, cg +1.3 → -2.0), which dropped them below the price-shopping bar. Always re-poll before pushing.
3. **The 5-leg moneyline guard can only be met through open exposure.** Every 5-favorite build that clears -10% EV needs the PIT, NYG and IND moneylines, three coin-flip sides that are already open from Tue/Thu. That build has P(hit) about 0.10 against the 0.22 aim. The most-likely-to-win build (DEN, WAS, KC, HOU, GB) has P 0.24 but EV -14.9%. Situational factors checked again in games.csv (2010-17 vs 2018-25, 60-90% favorites): divisional, road, rest and late-season divisional spots all sit within 2.5 pts of implied in both halves, with nothing stable. Omitted for the fourth straight Sunday.
4. **The board was thin for the 8th straight slate.** The best pair is 0.954 against the 0.97 floor; DK's alt-spread discount (cg +1.6 to +3.6) is real but smaller than on Tuesday. This is the Sunday 4-parlay minimum, all 2-leg, all team legs, all $50. Props with the -4 pt haircut run -4.6% EV or worse, so 4b QB/RB/WR variety is unmet again. The best raw-EV leg on the board, Emeka Egbuka Under 4.5 receptions (+2.6%, Pinnacle -180 vs DK -146), sits below the 0.65 pool bar (0.609).

## 2026-12-22 review (Tuesday run, ESPN Week 16 slate; Week 15 fully graded)
**Week 15 record (2026-12-15 tue/thu/sun), graded from ESPN final scores (nflverse cross-check)**
- **Parlays: 6-2, +$72.64 on $400**, against **-$17.12 expected** by our own fair probabilities. So about +$90 was luck.
  - Tue: 2-0, +$62.99 (expected -$2.54). Thu: 2-0, +$66.60 (expected -$3.79). **Tue+Thu: 4-0, +$129.59.**
  - Sun core: 2-2, -$56.95 (expected -$10.79). sun-2 lost on the Chiefs ML (NE won 23-20 on MNF; Mahomes 109 yds). sun-4 lost on the Commanders ML (ATL won 22-21). No bonus parlays (omitted).
- **Legs (unique): 13-2, all team legs.** Tue 4-0 (avg implied ~0.79), Thu 4-0 (~0.78), Sun 5-2 (~0.83). Both misses were favorites' moneylines lost by 1 and 3 points; neither was a news miss.
  - Cushion watch: the 13-13 BAL@PIT tie cashed both Steelers +12.5 and Ravens +9.5. Broncos +8.5 and the Broncos ML won by 1. Vikings +7.5 / +9.5 covered with a 3-point loss.
  - Core moneylines in the last two Sundays: 2-2. The alt-spread buy-downs went 11-0 this week.
- **Pick'ems: 8-7-1** (the BAL@PIT tie counts as a miss for PIT), against **11.0 expected**. Misses: KC 0.83, TB 0.73 (Rattler beat them 32-20), WAS 0.69, HOU 0.65, MIN 0.64, CIN 0.60, IND 0.51; tie PIT 0.58. **Season 79-36-1.** Near coin flips (0.50-0.58): PIT T, NYG W, IND L → week 1-1-1, running **7-8-1**. Underdog picks: none. A bad week (-3 vs expected), but every pick was the Pinnacle favorite; no foreseeable miss.
- **CLV (15 unique legs, `clp` vs publish `mkt`):** 4 positive, 2 flat, 9 negative, average **-0.65 pts**. Tue -1.9 (Colts -3.8, Lions -2.9, Steelers -1.2, Panthers +0.2), Thu -0.4, Sun -0.1. Tuesday legs have now closed against us two weeks running (-1.9 both weeks), while still going 8-0. Watch it: if Tuesday CLV stays negative a third week, move more of the early-week build to Thursday.
- **Early-week vs Sunday (running):** Tue/Thu parlays W10-15 **18-10, +$64.73**. Tue/Thu team legs **37-7** (84% vs ~0.78 implied). Tue/Thu props: none since Week 11 (cut). Sunday W15 core 2-2 (-$56.95).
- **Leg-cost check (-150..-500 bucket, picked legs):** W15 team 8-1. Running (W11-15): team **33-14** (70% vs ~0.77 implied), props 11-5. Team legs: 47 of the 60 needed for the rule.
- **Stake tiers:** all $50 again. **ML scorecard / bonus parlays:** none placed. **News bets:** none placed in Week 15 (the tracker logged 17 news events across 10 runs from Dec 15 to Dec 22, none at its thresholds).

**Line history:** +31,060 graded rows for the 13 Sun/Mon Week 15 games (tue/thu snapshots) and all 13 games in the sun snapshot went to history/legs-2.csv (5,638 TD/longest rows and 133 DNP rows skipped). Cross-check vs the ESPN DEN@LV box score: exact.
- Week 15 deduped: prop Overs 85.9 / 76.8 / 67.8 / 60.4% by bucket (-650+ / -400s / -250s / -150s) against DK implied 92.2 / 83.4 / 75.7 / 65.3: back to 5-8 pts under implied. **The -4 pt Over haircut stays.** Team legs 92.3 / 84.2 / 74.0 / 60.6% vs implied 93.9 / 83.2 / 75.9 / 65.9: in line with the market.
- **Picked legs: 194 graded, 75.3% hit vs 75.6% stated fair** (0.3 pts overconfident, the best reading yet). The halved model shading stays.
- history/legs-2.csv is now 18.0 MB: **start history/legs-3.csv next run** (20 MB cap).

**Lessons applied this run**
1. **Anchor the history windows to the consensus main line, not Pinnacle's posted main.** Pinnacle listed ARI@NO at NO -4.5 -130 while every other book sat at -6/-6.5. Keyed on Pinnacle's number, the history model put New Orleans team total Under 30.5 at 76% against a 70% market, and it topped the board. Re-anchored to the median main line of the 8 books, it dropped to 68%, below the market. The model now uses the books' median main spread and total.
2. **Re-poll before pushing, again.** At 18:08Z one pair cleared the floor (Browns +7.5 / Chiefs +8.5, 0.972). By 19:04Z DK had moved the Chiefs +8.5 from -268 to -277, the other books had moved away from the Chiefs and the Panthers after the Chiefs' MNF loss and the Rudolph news, and nothing on the board cleared 0.97. The slate was rebuilt from the re-polled prices.
3. **Market direction broke the ties.** Steelers +7.5/+9.5 (whole market moved away after Will Howard was named the starter) and Chiefs +8.5 were passed. The chosen legs either held (Browns +7.5, Cowboys +8.5) or moved toward us (Ravens +9.5: other books 0.867 → 0.887). The Saints +5.5 was a DK-only drift cheaper (-760 → -640) against a flat 0.89-0.90 at the other books, the pattern logged as a buy signal.
4. **Hedge, don't stack:** Browns +7.5 (parlay 1) and Ravens +9.5 (parlay 2) are opposite sides of CLE@BAL and can't both lose. No other game is shared.
5. **The board was thin for the 9th straight slate:** the best pair at the re-poll is 0.968. Both parlays are the 2-parlay minimum at $50, all team legs, no props (the best one-sided prop rung, Jawhar Jordan 25+ rush yds, sits below the 0.65 bar in a shared backfield on a rainy TNF).

## 2026-12-24 review (Thursday run, ESPN Week 16)
**Week 16 so far:** no game is final (HOU@PHI kicks off tonight). The record, CLV, line history and running tallies are unchanged from the 2026-12-22 review, and no rows were added to history/legs-2.csv. News bets: none placed.

**Tuesday slate, interim line movement (DK at publish → DK now, not CLV):** all four legs are about flat. Browns +7.5 and Ravens +9.5 still sit around BAL -3, Saints +5.5 around NO -6.5, and Cowboys +8.5 around DAL +3.5 (Lawrence a full participant).

**Lessons applied this run**
1. **The board cleared the floor for the first time in four early-week slates:** three pairs at 0.977-0.981. All three come from legs where DK is the cheapest of 8 books at the exact rung or price: Bears +3.5 -308 against -330 to -390, Texans +3.5 -583 against -590 to -750, Chargers ML -210 against -220/-225. The edge again comes from shopping the price, not from model shading (every shade is under 0.8 pts).
2. **One leg in two parlays, by design.** Texans +3.5 is the highest-probability leg (0.845, with history and Pinnacle agreeing), and both pairs that use it beat the alternative on P(hit). That is the 2-parlay cap. If Philadelphia wins by 4+ tonight, both parlays lose (-$100); grade whether concentrating on the top leg beats spreading across weaker legs.
3. **A leg the market moved away from, kept with a named reason.** The Bears main line drifted from -3.5 -114 to -101 after their secondary injuries, and history at -3.5 sits 3-4 pts under Pinnacle's 75.6%. It is kept because DK repriced first (it is now the cheapest book), the gap is below the 6-15 pt gaps that vetoed legs before, and 20 mph wind shortens margins. Grade it as a "moved away, DK already adjusted" case.
4. **Re-poll after the late injury news.** The Bears ruled out four defenders at 18:41Z. The 19:00Z re-poll left all three legs at or near their earlier prices (Texans -591 → -583), and the same three pairs cleared the floor.
5. **Week 17 lines are on the board early (main lines only, no Pinnacle).** The pick'ems cover all 32 games, with Week 17 priced at the 4-book consensus, and the Sunday run will re-pick them. Event-group calls for those games return nothing and cost 2 credits each: skip them next time (about 110 credits).

## 2026-12-27 review (Sunday run, ESPN Week 16)
**Week 16 so far:** six games are final: HOU 17 @ PHI 13 (Thu), GB 19 @ CHI 21, BUF 24 @ DEN 20 and LAR 13 @ SEA 20 (Fri), CIN 41 @ IND 23 and WAS 17 @ MIN 10 (Sat). All were graded from nflverse/ESPN.
- **Parlays: thu-1 won** (Bears +3.5 by 2, Texans +3.5 by 4): **+$27.59 on $50**, against -$0.95 expected.
  - thu-2 still needs the Chargers ML.
  - tue-1 and tue-2 are open (CLE@BAL, ARI@NO, JAX@DAL).
- **Legs (unique): 2-0, team.** Both were Tue/Thu buy-downs on short dogs or short favorites, and both cashed by 2.5 points or less of cushion past the main line.
- **Pick'ems: 5-1** against 4.11 expected. MIN 0.75 lost 17-10 (the Pinnacle favorite; no news missed). **Season 84-37-1.** The near-coin-flip row stays **7-8-1**. Underdog picks: none.
- **CLV:** Texans +3.5 **+0.3**, Bears +3.5 **-0.5**. Thursday legs stay near zero.
- **News bets / stake tiers / ML scorecard / bonus parlays:** no new data.

**Line history:** +10,652 rows for the six final games (tue/thu snapshots) went to the new **history/legs-3.csv** (2,720 TD/longest/defense rows and 202 DNP rows skipped).
- Prop Overs: 82.3 / 79.5 / 65.7 / 59.3% by bucket against DK implied 92.0 / 83.3 / 75.9 / 65.5.
- Team legs: 96.3 / 92.4 / 81.5 / 65.9% against 93.8 / 82.9 / 75.8 / 65.9 (low-scoring, dog-covering games).
- **Haircut audit (new, for the Tuesday review):** priced prop-Over candidates W10-16 (3,930 rungs, ~800 player-games) hit about 1.2 pts under the consensus no-vig `mkt`, not 4.
  - The -4 pt haircut was sized against DK implied, which sits about 3.5 pts above `mkt` on these rungs, so it may be double-counting.
  - By `cg`: ≤-1 hit 64.8% vs mkt 73.3% (DK dearest: avoid); -1..+3 74.3 vs 75.4; +3..+5 75.1 vs 74.9; +5+ 77.0 vs 75.3 (74 rungs, 47 players).
  - The gap from the haircut is about 1.5-1.9 SE: below the 2-SE rule, so **unchanged this run**. Proposal: if Week 16's Sun/Mon props hold the pattern, use a -1 pt haircut on Overs, and 0 where cg ≥ +3 with 4+ books.

**Lessons applied this run**
1. **Pinnacle can be the outlier at an alt rung.** Cardinals +14.5 was the only near-even leg on the board (-0.2%) because Pinnacle's 77.6% raw at 14.5 sits above all 7 other books (73-77% raw, about 71% no-vig). The consensus at 13.5 and 15.5 brackets it below Pinnacle, and the 24-window history sweep gives 66-75% (median 71%). The market also moved away all week (Slovis out, NO -4.5 → -7). Vetoed. When a Pinnacle-priced rung beats the neighbouring consensus rungs by 3+ pts, use the consensus.
2. **Sunday minimum built for hit rate, with caps.** Without that leg, the best pair is 0.963. The slate is four 2-leg parlays (P 0.53-0.64, EV -4.3% to -5.5%, all $50). No leg-side appears in more than two parlays, and none touches an open Tue/Thu side.
3. **Recent-form adversarial check moved one leg.** Falcons +8.5 had the best pair EV. Atlanta lost by 9+ in 3 of its last 5, starts Daniel Jones with no Bijan or London, and the market moved away (+2.5 → +3.5), so it was limited to one parlay. Grade whether the "depleted offense, priced by the market, DK cheapest" legs hold up.
4. **DK drift cheaper across the whole Sunday board.** Every chosen leg's DK price fell 50-100 cents since Monday while the consensus moved only 0-3 pts. That is why every leg is 1.8-3.2 pts cheaper than the median book. Grade these against CLV.
5. **Bonus parlays omitted for the 5th straight Sunday** (best 5-leg team build -10.6%; the ML builds that clear -10% need two open Tue/Thu sides and have P 0.085). 4b variety unmet again (best props -3.7% to -5.6% after the haircut; see the audit above).

## 2026-12-29 review (Tuesday run, ESPN Week 17 slate; Week 16 fully graded)
**Week 16 record (2026-12-22 tue/thu/sun), graded from final scores (games.csv/nflverse, ESPN scoreboard cross-check)**
- **Parlays: 5-3, +$8.42 on $400**, against **-$15.27 expected** by our own fair probabilities.
  - Tue: 2-0, +$65.32 (expected -$3.55). Thu: 2-0, +$64.06 (expected -$2.10). **Tue+Thu: 4-0, +$129.38.**
  - Sun core: 1-3, -$120.96 (expected -$9.62). SF's 9 points (lost 20-9 at KC) sank sun-1 and sun-3: both 49ers team-total Overs (17.5 / 19.5) lost on one script. Falcons +8.5 lost by 17 (sun-4), the "depleted offense" leg flagged in last Sunday's lessons. Bonus parlays omitted.
- **Legs (unique): 14-3, all team legs.** Tue 4-0 (avg implied ~0.79), Thu 3-0 (~0.77), Sun 4-3 (~0.80).
  - Lesson: **two team-total Overs on the same team in two parlays doubled one bad script.** Treat a team total on a single offense like a shared leg: it may appear in one parlay only, the same as the "no leg in more than two parlays" cap, but stricter for team totals.
  - The "depleted offense, DK cheapest" leg (Falcons +8.5) lost by 8.5 points. One case; grade the pattern again before acting.
- **Pick'ems: 14-2** (newest pre-kickoff pick), against **10.4 expected**. Misses: MIN 0.75 (lost 10-17 to WAS) and SF 0.59 (lost 9-20 at KC). **Season 93-38-1.** Near coin flips (0.50-0.58): NYJ 0.57 W → running **8-8-1**. Underdog picks: none.
- **CLV (14 unique legs, `clp` vs publish `mkt`):** 7 positive, 1 flat, 6 negative, average **+0.14 pts**. **Tuesday legs +1.0** (Cowboys +2.9, Saints +1.7, Ravens +1.1, Browns -1.7): this breaks the two-week run of -1.9, so the "move early-week builds to Thursday" trigger does not fire. Thu -0.0 (Bears -0.5, Texans +0.3, Chargers +0.2). Sun -0.4 (Jets -2.1, the rest within ±0.7).
- **Early-week vs Sunday (running):** Tue/Thu parlays W10-16 **22-10, +$194.11**. Tue/Thu team legs **44-7** (86% vs ~0.78 implied). Tue/Thu props: none since Week 11 (cut). Sunday W16 core 1-3 (-$120.96); Sunday legs 4-3. Sunday has now trailed Tue/Thu for three straight weeks (W14 3-1, W15 2-2, W16 1-3 vs Tue/Thu 4-0 each week). The original premise (Sunday safer because inactives are known) no longer holds on team legs. Keep watching, but don't move money on three weeks.
- **Leg-cost check (-150..-500 bucket, picked legs):** W16 team 6-3. Running (W11-16): team **39-17** (70% vs ~0.77 implied), props 11-5. Team legs: 56 of the 60 needed for the rule.
- **Stake tiers:** all $50 again. **ML scorecard / bonus parlays:** none placed. **News bets:** none placed in Week 16.

**Line history:** +24,018 graded rows for the 10 Sun/Mon Week 16 games (tue/thu/sun snapshots) went to history/legs-3.csv (5,015 TD/longest/quarter rows and 421 DNP rows skipped).
- Week 16 Sun/Mon deduped: prop Overs 87.3 / 77.9 / 70.9 / 57.0% by bucket (-650+ / -400s / -250s / -150s) against DK implied 92.3 / 83.5 / 75.9 / 65.3. Team legs 84.4 / 77.9 / 72.9 / 67.8% vs implied 93.8 / 83.3 / 75.7 / 65.6 (a low-scoring week: favourites' and Overs' short rungs missed).
- **Haircut audit follow-up:** last week's proposal was to cut the Over haircut to -1 pt if Week 16 Sun/Mon held the pattern. It didn't: the priced prop-Over candidates (63 rungs) hit 66.7% against a 76.7% `mkt`. **The -4 pt Over haircut stays**, and the proposal is withdrawn.
- **Picked legs: 208 graded, 75.5% hit vs 75.6% stated fair.** Calibration is on the money, so the halved model shading stays.

**Lessons applied this run**
1. **The sensitivity sweep vetoed the board's best-EV side again.** Steelers +3.5 (-215, Pinnacle 67.7%) was in the top pair (Vikings ML / Steelers +3.5, 0.965). games.csv puts a 1.5-point road favourite winning or losing by 3 or fewer at 53-65.5% in all nine windows, all below the market. It joins the 49ers -3.5 and Cardinals +14.5 cases. Short buy-downs around small spreads are where Pinnacle and history disagree most.
2. **A leg the market keeps moving away from is passed even when DK is cheapest.** Jaguars +5.5 (-720, cg +2.7) was in floor-adjacent pairs. The consensus Jaguars ML has slid from 0.82 to 0.75 since Saturday (WR injuries: Hunter, Thomas, Cameron Questionable) and DK chased it (-990 → -710). That is a market leaving the side, not a DK discount.
3. **The power model is overruled by QB news, as designed.** The EPA ratings make the Jets (+0.043 net) better than the Vikings (-0.024), but they're built on Geno Smith, who has an MCL sprain and may give way to rookie Klubnik. The market moved toward MIN (consensus 0.667 → 0.68). The power shade stays zero for QB-change teams, and the Vikings ML is kept with that news risk disclosed. Grade it: if Geno plays and MIN loses, this is a Tuesday news miss of the kind the 4.0 rules warn about.
4. **No pair clears the floor for the 10th early-week slate in 11** (best after vetoes 0.955). This Tuesday the edge isn't in DK's alt-spread discount: the dog buy-downs that carried Weeks 13-16 show cg ≤ 1 at the exact rungs. The slate is the 2-parlay minimum at $50, built for P(hit) (0.605 and 0.672) with one leg (Bills ML) in both parlays. Expected cost: about 2% per moneyline leg and 3% per alt spread (backtest); EV -4.5% and -5.6%.
5. **Thursday's run inherits open exposure on BUF@MIA, MIN@NYJ and DEN@NE.** Only opposite sides may be added there, and the Jets' QB ruling (expected Wednesday or Thursday) is the key re-check.

## 2026-12-31 review (Thursday run, ESPN Week 17)
- **No Week 17 game is final yet**, so the record (Week 16: parlays 5-3, +$8.42), pick'ems (93-38-1), CLV, line history and running tallies are unchanged from the 2026-12-29 review.
- **Open Tuesday legs:** Bills ML, Vikings ML and Broncos +3.5. Geno Smith was limited Wednesday, which raises the chance the Vikings ML becomes the Tuesday news miss flagged on Tuesday.

**Lessons applied this run**
1. **The power model was overruled by an injury cluster.** With a small EPA power shade switched on, the Lions buy-ups (+10.5 to +17.5) topped the board (pairs up to 0.975). The market has moved 4-6 pts away from Detroit since Monday (three safeties and two tackles hurt, a short week after MNF). I zeroed DET's shade like a QB change, and the Lions legs fell under the floor. Grade it: if DET covers +10.5 easily, the zero-out cost us a floor-clearing pair.
2. **The movement filter was applied to the top pair again.** Titans +8.5 (cg +3.6) moved away all week (PIT -1.5 → -2.5) and was passed, while the opposite side (Steelers +3.5, PX -230 → -272) was used. This tests the "market leaving the side" rule directly in one game.
3. **The 11th early-week slate in 12 with no pair clearing 0.97** (best clean pair 0.959). It is two $50 parlays with the higher-probability leg (Packers +7.5, 85%) shared, following Tuesday's shared-risk logic. Watch the Monday news on GB.
4. **Tuesday's sweep veto, revisited:** Steelers +3.5 was vetoed on Tuesday at PIT -1.5. With the spread at -2.5 the history sweep now brackets the market (0.694-0.739 vs 0.702), so it passes. Short buy-downs depend on where the main line sits, so re-run the sweep at every re-poll.
