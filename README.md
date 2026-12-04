# Do High Gas Prices Sink the President's Party?

An empirical test of a common political claim: that rising gas prices cost the
president's party in U.S. midterm elections. The project uses 46 years of
public data (12 midterms, 1978–2022) at both the national and state level.

**Answer: only a little, and only through approval.** Gas prices clearly pull down
presidential approval: about −2 points per 10% real rise, measured over 574 months of
Gallup polls. Approval in turn drives midterms. But following that chain, a 20% gas spike
costs the president's party only about 0.7 points of House vote, small next to a typical
3-point midterm loss. There's no robust *direct* gas effect beyond approval, nationally or
comparing states within the same election.

![timeline](reports/figures/timeline.png)

## Findings

| | Result |
|---|---|
| Gas price change vs. swing (national, n = 12) | r = 0.16, slope not significant (p = 0.38) |
| Presidential approval vs. swing | r = 0.60, the strongest single predictor |
| Gas → approval (574 months, president fixed effects) | 10% real gas rise ≈ −2.0 approval points (p < 0.001) |
| How fast | approval dips within 1 month (−1.4, p = 0.005), then fades over ~a year |
| Who reacts | independents most (−2.2), president's own party least (−1.1) |
| Gas → approval → swing (mediation) | 20% gas rise ≈ −0.7 pts of House vote (SE 0.3) |
| Gas, holding approval fixed | slightly *positive*, but driven by 2022 (p = 0.31 without it) |
| State panel, year fixed effects | no gas penalty in any specification |

![approval and gas](reports/figures/approval_gas_timeline.png)

The positive coefficient after controlling for approval is most likely a
**bad-control artifact**. If gas prices hurt the president *through* approval,
controlling for approval removes that channel, and the leftover gas coefficient
picks up whatever else happened in high-gas years. 2022, for example, had both
a gas spike and the *Dobbs* ruling.

Full regression tables: [`reports/results.md`](reports/results.md) (midterms) and
[`reports/approval_gas.md`](reports/approval_gas.md) (monthly approval).

## Covariance: the three links, by hand

A plainer look at the same chain using covariance,
cov(X, Y) = Σ(x − x̄)(y − ȳ) / (n − 1), computed step by step in
[`src/covariance.py`](src/covariance.py) and checked against numpy.

| Pair | n | Covariance | Correlation (r) |
|---|---|---|---|
| Real gas price vs approval (monthly) | 574 | −4.86 | −0.49 |
| Approval vs midterm swing | 12 | +13.71 | +0.59 |
| Gas % change (2y) vs midterm swing | 12 | +9.72 | +0.16 |

![covariance pairs](reports/figures/covariance_pairs.png)

- **Gas and approval move in opposite directions.** Months with above-average gas prices
  tend to have below-average approval.
- **Approval and swing move together.** Popular presidents lose fewer House votes. 1998 and
  2002 contribute the largest positive products (about +58 each).
- **Gas and swing look positive, but one year drives it.** 2022 alone contributes +87.7 of
  the 106.9 sum of products. Without 2022 the covariance is close to zero.
- **Covariances can't be compared across pairs.** Pairs 2 and 3 have similar covariances but
  very different correlations, because gas % change is spread far more widely (−34 to +62)
  than approval. Correlation divides out each variable's standard deviation, so it has no
  units and can be compared.

Caveat: pair 1 uses gas price *levels*, so part of the relationship reflects which
president was in office when gas was expensive. The regressions above control for that.

## 2026 forecast

Made the night before the Nov 3, 2026 election and saved with a timestamp in
[`reports/forecast_2026.json`](reports/forecast_2026.json). With approval near 38% (polling
average; Gallup ended its series in Feb 2026) and real gas up 29% since 2024, the models
expect a Republican House swing of about −4 points and roughly 183 Republican seats
(80% range 156–210), short of a majority. `src/score_2026.py` scores the forecast once
results are entered in `data/manual/results_2026_prelim.csv`.

### Senate forecast

Made on election day at 4:07 PM MST (6:07 PM ET), just after the first polls closed and
before any results were viewed. Saved in
[`reports/forecast_senate_2026.json`](reports/forecast_senate_2026.json).

It's a **fundamentals-only** model with no polls and no candidate information. Each state's
2024 presidential vote serves as its baseline. Every state is shifted by the national swing
from the House models, and the model simulates 100,000 elections with a shared national error
plus a 5-point state error. The 5 points is an assumption covering candidates and incumbency.

| | Model A (approval) | Model B (gas + approval) |
|---|---|---|
| Republican seats (median) | 50 | 51 |
| 80% range | 46–54 | 47–54 |
| Chance Republicans keep control | 60% | 70% |

Republicans start with 53 seats and keep control at 50 because the Vice President breaks ties.
The model's most likely Democratic pickups are North Carolina and Maine.

Caveat: live data sources were unreachable on election day, so the 2024 state results and the
2026 seat list in [`data/manual/senate_2026_races.csv`](data/manual/senate_2026_races.csv) were
entered from pre-election knowledge and should be checked against official sources.
`src/score_2026_senate.py` scores the forecast race by race once results are entered in
`data/manual/senate_results_2026.csv`.

## 2026 results

**Short version:** Democrats won the House and the Senate, and the swing was about twice what our models predicted. The *direction* was right, but the size was badly underestimated. Adding gas prices did **not** help.

**Not final.** Everything below uses *unofficial* numbers, mainly the Wikipedia pages for the [House](https://en.wikipedia.org/wiki/2026_United_States_House_of_Representatives_elections) and [Senate](https://en.wikipedia.org/wiki/2026_United_States_Senate_elections) elections (read Dec 3-4, 2026). House results were "declared 99.5%" with 2 seats (LA-05, LA-06) still in runoffs. Nothing here is certified by state officials. I could not reach the Cook Political Report tracker (HTTP 403), AP, or any secretary of state site, so the vote totals are unverified and sources disagreed by up to ~0.2% on some vote totals. Per-race Senate percentages were not checked against certified state results. Re-run `src/score_2026.py` and `src/score_2026_senate.py` once certified numbers exist. The score scripts' output is in `reports/score_2026.json` and `reports/score_senate_2026.json`.

### House (locked forecast vs. unofficial result)

Actual: Republicans 42.8% of the two-party national vote (50,285,925 R vs 67,209,480 D), a swing of **-8.3 points** from 2024 (51.1%). Seats: 173 R, 260 D, 2 pending.

| | Predicted | Actual | Inside 80% interval? |
|---|---|---|---|
| Rep. seats (both models share one seat forecast) | 183 (range 156-210) | 173 (+ up to 2 pending) | Yes |
| National swing, Model A (approval only) | -4.0 | -8.3 (miss by 4.3) | No (range -6.8 to -1.1) |
| National swing, Model B (gas + approval) | -3.3 | -8.3 (miss by 5.0) | No (range -5.9 to -0.7) |

The seat forecast landed inside its range only because that range is very wide (about 55 seats).

### Senate (35 races, unofficial results)

| | Model A (approval) | Model B (gas + approval) |
|---|---|---|
| Predicted R seats (median) | 50 | 51 |
| Actual R seats | 44 | 44 |
| Inside 80% range? | No | No |
| Predicted control | R kept control (60%) | R kept control (70%) |
| Actual control | Democrats | Democrats |
| Correct race calls | 28/35 | 28/35 |
| Brier score (0 = perfect, 0.25 = coin flip) | 0.128 | 0.142 |
| Average miss in R vote share | 4.4 pts too Republican | 5.1 pts too Republican |

Both models called the **wrong control** of the Senate.

### Did adding gas help?

No. Model A (approval only) was closer on the House swing (4.3 vs 5.0 points off), the Senate Brier score (0.128 vs 0.142), and the Senate vote share (4.4 vs 5.1 points off). Model B was also more confident and so more wrong. With one election this is not strong evidence either way, since both missed by a lot, but gas did not rescue the forecast. Note that the models only measured gas as a price change; they could not capture things like a war or other shocks that coverage tied to high gas prices.

### Missed Senate races

Both models missed the same 7 races, all Democratic wins the model had as Republican favorites: **Alaska, Iowa, Kansas, Mississippi, Ohio, South Carolina, Texas.** Mississippi (model gave Republicans 92-94%) and South Carolina (82-86%) were the worst misses. Likely reasons:

- **The approval rating was outside the data.** Approval near 38% is below every historical observation the models were fit on, so the forecast extrapolated and probably understated the effect.
- **Candidate effects were ignored.** The model used only the 2024 presidential vote plus a 5-point random state error. It did not know who was running. Strong candidates (e.g. Sherrod Brown in Ohio, Mary Peltola in Alaska, Roy Cooper in North Carolina) and weak or scandal-hit ones were all treated alike.
- **Misses were all in one direction.** That points to the shared national swing being too small, not to random state noise.
- **Only about 10 historical midterms** feed the models, so the intervals were too narrow to begin with.

The races with independent challengers (ID, MT, NE, SD) have no two-party share in the results file, since the main opponent was not a Democrat.

### 2024 input check

I compared the 2024 Trump/Harris percentages in `data/manual/senate_2026_races.csv` to the state results on the [Wikipedia 2024 election page](https://en.wikipedia.org/wiki/2024_United_States_presidential_election). **No state differed by more than 0.3 points.** That page is itself not an official source; I did not check state certified results.

### Still uncertain

- House: 2 seats in Louisiana pending; vote totals not certified and may shift slightly.
- Senate: all winners are as reported by Wikipedia; close races such as Mississippi (49.4 D vs 48.5 R) and Louisiana (50.9 R vs 49.1 D) could still change in recounts or canvass. Percentages are not certified.
- The `src/score_2026.py` script was lightly patched (boolean/JSON conversion) because it crashed when saving its output; the scoring logic is unchanged and the forecast files were not touched.

## Interactive dashboard

`dashboard/index.html` is a single self-contained file. Open it in a browser, or
host it on GitHub Pages. It includes:
- a national scatter where you choose the comparison variable (gas, approval, inflation and more)
- a state tile map and a within-year scatter for each midterm
- a coefficient plot comparing every model's gas estimate with 95% confidence intervals

## How it works

```
src/fetch_data.py          download raw data (EIA, BLS, BEA, MIT Election Lab, Gallup via UCSB)
src/build_dataset.py       clean + merge -> data/processed/{national,state_panel}.csv
src/approval_analysis.py   monthly gas -> approval models + mediation -> reports/approval_gas.md
src/covariance.py          by-hand covariance/correlation for the three pairs + figure
src/analysis.py            midterm regressions, figures, reports/results.md
src/forecast_2026.py       pre-election 2026 forecast
src/score_2026.py          score the forecast against results
src/build_dashboard.py     bake results into dashboard/index.html
notebooks/analysis.ipynb  step-by-step walkthrough of the analysis
```

### Run it

```bash
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python run_all.py
```

One manual step: the MIT House file sits behind a Harvard Dataverse sign-in form.
Download `1976-2024-house.tab` from https://doi.org/10.7910/DVN/IG0UN2 into
`data/raw/`. The script tells you if it's missing.

## Data

| Variable | Source | Level |
|---|---|---|
| House election results | MIT Election Data + Science Lab, 1976–2024 | district |
| Retail gasoline price (monthly) | EIA Monthly Energy Review, Table 9.4 | national |
| Motor gasoline price (annual) | EIA State Energy Data System (SEDS) | state |
| Crude oil cost | EIA Monthly Energy Review, Table 9.1 | national |
| CPI-U, unemployment rate | BLS public API | national / state |
| Per-capita personal income | BEA SAINC1 | state |
| Presidential approval | Every Gallup poll 1977–2025, via the UCSB American Presidency Project | national (monthly) |

## Method

- **Outcome ("swing"):** change in the president's party's share of the two-party
  House vote, midterm year vs. the presidential year two years earlier. Only
  districts with both a Democrat and a Republican on the ballot count, so unopposed races don't distort the share.
- **Gas price change:** % change in the real (2024-dollar) gas price over the same two-year window.
- **National models:** OLS with robust (HC1) standard errors, adding one control at a time
  because n = 12. Includes a leave-one-out sensitivity check.
- **Monthly approval (574 months):** approval on log real gas price, with president fixed
  effects, unemployment, inflation, time in office, and rally-event dummies (Iran hostages,
  Gulf War, 9/11, Iraq). Robustness: per-president time trends, and a 12-lag model in monthly
  changes. Newey-West (HAC) standard errors. Mediation combines the monthly gas → approval
  estimate with the midterm approval → swing estimate (delta-method SE).
- **State panel (584 state-midterms):** weighted by number of districts. Pooled models
  cluster SEs by year. Fixed-effects models (year, and year + state) cluster by state.
  Robustness checks keep only mostly-contested states and drop 2022.

## Limitations

- Only 12 midterms, so national estimates are imprecise.
- SEDS state gas prices are annual averages and include Nov–Dec, after the election.
- Gas prices move mostly together nationwide, so within-year state variation is small.
- House vote totals mix in incumbency and redistricting effects. Seat counts computed
  from the data differ from official tallies by 1–2 seats in some years.
- The month-to-month model shows the approval dip fading within about a year, while the
  levels model implies a lasting effect. The truth is likely in between, so the
  0.7-point mediation estimate is closer to an upper bound.
- Correlation, not proof: gas spikes often coincide with other bad news (wars, recessions).
  The controls catch some of that, not all.

## Ideas for extending it

- Forecast the 2026 midterm out of sample (as of Nov 2, 2026, the election is tomorrow).
- Add presidential-year elections as a placebo test.
- Use county-level commuting data (miles driven) to test whether gas hits car-dependent areas harder.
- Bootstrap the mediation estimate instead of the delta method.
- Use oil supply shocks (e.g. OPEC decisions) as an instrument for gas prices, to get closer to causation.
