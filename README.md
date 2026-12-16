# What should a funder pay to add incentives to vaccination camps?

I would decline the **$12 per eligible child** bid in Bauchi, Nigeria, on the evidence for preventing deaths before age five. For a camp that already provides reliable service, the reference case supports **$9.63 per eligible child** at the funding threshold used here. The bid would make sense if more of the trial effect carried over or if the implementer could substantiate benefits beyond early childhood.

![Funding ceilings compared with the $12 bid. The reference, conservative and first-measles-dose cases fall short. The broader-benefit illustration clears the bid.](results/funding-ceilings.png)

*The first three estimates value reductions in under-five mortality. The last applies a further adjustment from a different program. That assumption changes the decision.* [Under-five calculations](results/mortality_bridge.csv) · [Broader-benefit sensitivity](results/package_scope.csv)

## What changes when families receive an incentive?

In the Rajasthan trial, offering lentils for vaccination and plates for completion raised full-series completion by **20.8 percentage points** (95% interval 9.3 to 32.3) relative to reliable camps alone. The clearest difference was in how many families returned after the first visit. [Trial, Table 2](https://www.povertyactionlab.org/sites/default/files/research-paper/Improving%20immunisation%20coverage%20in%20rural%20India.pdf) · [Trial contrasts](results/contrasts.csv)

| Children aged 12–36 months in villages with camps | Camp only | Camp plus incentives |
| --- | ---: | ---: |
| At least one reported shot | 294/379 (77.6%) | 283/382 (74.1%) |
| BCG scar among children examined and classifiable | 167/334 (50.0%) | 168/336 (50.0%) |
| Completed the series among all with known shot count | 68/379 (17.9%) | 148/382 (38.7%) |
| Completed among children who started | 68/294 (23.1%) | 148/283 (52.3%) |

Completion here means at least five reported shots at ages 12–36 months. It does not guarantee that each vaccine was given on time. The identical rates of scarring from the early tuberculosis vaccine provide a second check on initiation. The comparison among starters describes dropout. The offer itself could have changed which families started. [Endline file](https://dataverse.harvard.edu/api/access/datafile/1581016) · [Reconstructed outcomes](results/mechanism.csv)

## What does a completion buy in Bauchi?

The answer depends on which doses a child would otherwise miss. The largest Rajasthan differences occurred at the third and fourth shots. In the Bauchi model, measles accounts for about 5.4% of the direct risk of death from vaccine-preventable diseases in an unvaccinated child (0.173% out of 3.23%). A calculation that credits several doses therefore matters for the bid. [Trial, discussion](https://www.povertyactionlab.org/sites/default/files/research-paper/Improving%20immunisation%20coverage%20in%20rural%20India.pdf) · [Disease burden, I208–I209](https://docs.google.com/spreadsheets/d/1mTKQuZRyVMie-K_KUppeCq7eBbXX15Of3jV7uo3z-PM/edit)

| Under-five protection credited | Share of trial gain retained | Deaths averted per 1,000 eligible | Value at the $12 bid, relative to benchmark | Maximum extra per eligible child at 6× |
| --- | ---: | ---: | ---: | ---: |
| Broader Nigerian dose pattern | 22.2% (conservative) | 1.11 | 3.23× | $6.47 |
| Broader Nigerian dose pattern | 33.0% (reference) | 1.66 | 4.81× | $9.63 |
| First measles dose only | 22.2% (conservative) | 0.097 | 0.28× | $0.56 |
| First measles dose only | 33.0% (reference) | 0.144 | 0.42× | $0.83 |

Each estimate includes 0.75 indirect deaths prevented per direct death prevented. The multi-dose model already includes that allowance and credits doses even for children who never finish the series. The measles calculation assumes that a timely first dose would otherwise be missed. If an incentive simply moves the visit earlier, even this narrower calculation can overstate its value. [Mortality calculations](results/mortality_bridge.csv)

## How much of the trial gain might transfer?

The reference case projects 6.9 additional completions per 100 eligible children. That retains 33.0% of the Rajasthan gain after allowing for uncertainty in a single trial, reporting error and differences in existing coverage. The more conservative reporting assumption retains 22.2%, or 4.6 additional completions per 100. [Inputs](data/bridge_inputs.csv) · [Sensitivity calculations](results/validity_sensitivity.csv)

At the sixfold funding threshold used here, under-five benefits alone would need 41.1% of the trial gain to transfer. GiveWell’s full Bauchi example rises from 10.5 times its benchmark for under-five mortality to 20.0 times after other effects and program adjustments. Applying that ratio would lower break-even retention to 21.6% and raise the conservative and reference ceilings to $12.32 and $18.34. The proposal lacks local evidence for that uplift. [Simple CEA, rows 21–41](https://docs.google.com/spreadsheets/d/1mTKQuZRyVMie-K_KUppeCq7eBbXX15Of3jV7uo3z-PM/edit) · [Break-even calculation](results/package_scope.csv)

<details>
<summary>How the three adjustments produce the reference case</summary>

The multipliers act on the observed gain in sequence. Multiplying 0.628 × 0.880 × 0.597 gives approximately 33.0% using the unrounded inputs.

| Adjustment | Low / reference / high multiplier | How the reference value was chosen |
| --- | --- | --- |
| Statistical shrinkage | 0.338 / 0.628 / 0.957 | The Kenyan incentive-plus-reminder versus control difference sets the width of a prior centered on zero. |
| Internal validity | 0.183 / 0.880 / 1.000 | I borrow GiveWell’s 12% discount for its Nigerian trial as a reference judgment. |
| External validity | 0.217 / 0.597 / 1.000 | I scale by the fraction still missing basic vaccination in Bauchi relative to the Rajasthan camp-only arm. |

The Rajasthan card comparison covered 169 children. Differences in overreporting (+9 points) and underreporting (−8 points) yield a 17-point stress test. The intervals overlap and the authors found no evidence of differential social-desirability bias. Applying half the gap gives the conservative internal-validity multiplier of 0.591. Applying the whole gap gives 0.183. Neither measures the bias in the full sample. [Appendix 1, Table A3](https://www.povertyactionlab.org/sites/default/files/research-paper/Improving%20immunisation%20coverage%20in%20rural%20India.pdf) · [Main CEA, H29](https://docs.google.com/spreadsheets/d/1mTKQuZRyVMie-K_KUppeCq7eBbXX15Of3jV7uo3z-PM/edit)

Rajasthan camp-only completion was 17.9%. Nigeria’s 2024 DHS Table 10.4 reports 51.4% basic-antigen coverage among Bauchi children aged 12–23 months. For comparability with the earlier sensitivity, the model uses the 51% displayed on Map 10.1. Statewide coverage is a proxy for what comparable clinics would achieve under reliable camp-only service. [DHS, Table 10.4 and Map 10.1](https://health.gov.ng/wp-content/uploads/2025/10/NDHS-2024-Final-Report_Disseminated17102025.pdf) · [Scenario design](DESIGN.md)

</details>

<details>
<summary>How the dose mix, benchmark and full-program costs enter the calculation</summary>

The 0.22 / 0.27 ratio combines GiveWell’s estimate of the Nigerian trial’s gain in weighted vaccination coverage with IDinsight’s 2020 strict-completion gain. GiveWell’s 2020 and 2021 analyses also reported a 22-point adjusted gain using their earlier method. I pair these older trial estimates with December 2024 Bauchi inputs of 5.7% under-five vaccine-preventable mortality and 52% package efficacy. This cross-vintage calculation is an assumption about the camp’s dose mix. [Nigerian trial, p. 28](https://files.givewell.org/files/DWDA%202009/NewIncentives/IDinsight_Impact_Evaluation_of_New_Incentives_Final_Report.pdf) · [GiveWell’s 2020 interpretation](https://www.givewell.org/international/technical/programs/new-incentives/november-2020-version) · [December 2021 analysis](https://www.givewell.org/international/technical/programs/new-incentives/december-2021-version) · [Dose weighting](https://www.givewell.org/international/technical/programs/new-incentives) · [December 2024 workbook](https://docs.google.com/spreadsheets/d/1mTKQuZRyVMie-K_KUppeCq7eBbXX15Of3jV7uo3z-PM/edit)

GiveWell changed its benchmark in November 2025. One unit values doubling one year’s consumption for one person starting around $2.15/day in 2017 purchasing-power terms. Its benchmark delivers about 0.00333 units per dollar and the funding threshold applied here is 6×. This calculation values an under-five death averted at approximately 116 units, following GiveWell’s New Incentives analysis. Divide mortality value per dollar by the benchmark. This screen omits household consumption, morbidity, benefits after age five and costs shifted to other providers. A funding decision would need those items and a local incremental bid. [Benchmark and funding policy](https://www.givewell.org/how-we-work/our-criteria/cost-effectiveness/cost-effectiveness-models) · [Benchmark calculation, B11](https://docs.google.com/spreadsheets/d/1o0l0xucYBa8rjVKwDHh_K5PZTN6GeoenaKz77bTMXa4/edit) · [Mortality valuation](https://www.givewell.org/international/technical/programs/new-incentives) · [Formulas](DESIGN.md)

GiveWell’s Bauchi example models the full New Incentives program at $18.21 per enrolled child and 20.0× its benchmark. Its adjustments cover deaths after age five (+18%), developmental income (+28%), consumption (+5%), other program effects (+50%), grantee factors (−7%), leverage (−4%) and displacement of other funding (−9%). The camp bid buys only the addition of incentives and is priced per eligible child, including those who never enroll. Transferring the full program’s value requires evidence about those differences. [Simple CEA, H10 and rows 21–41](https://docs.google.com/spreadsheets/d/1mTKQuZRyVMie-K_KUppeCq7eBbXX15Of3jV7uo3z-PM/edit)

</details>

## Before committing funds

Ask for dated dose records from comparable clinics with reliable service, the number of eligible children including those who never attend, and the full cost of handling added visits. Track which doses would otherwise be missed during a phased rollout.

Neighboring villages recorded 28 completions among 265 children near camp-only sites and 61 among 302 near incentive sites (10.6% versus 20.2%). The published relative risk was 1.9 (95% interval 1.1–2.8). The bid calculation excludes these potential gains. Count families once across sites and include the expense of serving them. [Near-camp counts](results/mechanism.csv)

The trial recorded 4.5 shots per camp-day without incentives and 13.4 with them. Higher attendance spread fixed staff costs over more vaccinations. A clinic near capacity could instead face longer queues, stockouts or displaced care. Check staffing, waiting times and stock records before offering a higher price. [Trial, Table 3 and camp logs](https://www.povertyactionlab.org/sites/default/files/research-paper/Improving%20immunisation%20coverage%20in%20rural%20India.pdf)

## Why use a wider interval than the paper?

Villages were randomized, and children at one camp share staff and supplies. I give each child equal weight because the bid is per eligible child, but allow outcomes within a village to move together. The block-adjusted check gives a similar range. Equal village weights answer a different question about the typical village. [Block-adjusted calculation](results/block_robustness.csv) · [Weighting and prices](results/weighting_budget.csv)

<details>
<summary>Compare weighting, village clustering and the earlier $100-per-completion exercise</summary>

The published mixed model reports 21 points (15 to 28). The archived code groups by household code first and by village within that code. Household codes recur across villages. Replaying this specification gives 21.16 points (14.58 to 27.75). Grouping by village first gives 18.24 (7.22 to 29.25). The choice of grouping changes the amount of uncertainty attributed to shared conditions. [Table 2](https://www.povertyactionlab.org/sites/default/files/research-paper/Improving%20immunisation%20coverage%20in%20rural%20India.pdf) · [Authors’ code](https://dataverse.harvard.edu/api/access/datafile/2435322) · [Hierarchy replay](audit_interval.py)

The following exercise holds the adjustments fixed and prices a completion at $100. Its break-even percentages differ from the mortality-based calculation above because they value a different outcome.

| Comparison | Gain in percentage points | Approximate 95% interval | Maximum at $100/completion, full transfer → reference transfer | Trial gain needed locally for a $12 bid at $100/completion |
| --- | ---: | --- | ---: | ---: |
| Give each observed child equal weight | 20.80 | 9.34 to 32.27 | $20.80 → $6.86 | 57.7% |
| Give each observed village equal weight | 16.11 | — | $16.11 → $5.32 | 74.5% |
| Compare children within the same geographic block, account for village assignment | 21.39 | 10.71 to 32.07 | — | — |

</details>

<details>
<summary>What other trials suggest about the design of an incentive</summary>

<a id="other-evidence"></a>

- North West Nigeria. IDinsight randomized 167 clinic catchments. Its package raised strict full immunization by 27 points (95% CI 23–31). It combined cash, education and clinic support. GiveWell’s April 2020 grant page reports that the cost per enrolled child fell from about $39 in 2020 to about $18 in 2024. [IDinsight trial](https://files.givewell.org/files/DWDA%202009/NewIncentives/IDinsight_Impact_Evaluation_of_New_Incentives_Final_Report.pdf) · [GiveWell’s grant update](https://www.givewell.org/research/incubation-grants/new-incentives/april-2020-grant)
- Haryana, India. In the authors’ 2020 evaluation, payments that rose over the vaccination schedule cost $61 per additional fully immunized child under the low-payment design and $93 under the high-payment design. A payer’s spending objective can favor a different design from the one that produces the most vaccinations. The later paper found that community information hubs plus reminders performed best on immunizations per dollar. [Cost comparison, executive summary](https://files.givewell.org/files/DWDA%202009/Interventions/SMS_reminders_for_vaccination/Banerjee_et_al.%22Evaluating_the_impact_of_interventions_to_improve_full_immunisation_rates_in_Haryana_India%2C%222020.pdf) · [Later published analysis](https://economics.mit.edu/sites/default/files/2025-07/ecta200717%20%281%29.pdf)
- Kenya. In Gibson and colleagues’ M-SIMU trial, 364/406 children in the SMS-plus-200-shilling group completed vaccination by 12 months, compared with 332/388 receiving SMS alone and 296/360 in the control group. A setting with high initial coverage leaves less room to improve. The two Kenyan comparisons also show why it matters whether a funder is buying reminders plus cash, or adding cash to an existing service. [Gibson et al., 2017](https://pubmed.ncbi.nlm.nih.gov/28288747/)

</details>

## Reproduce or price a bid

From the repository root, use Python 3.11 or later. Check the saved results before running the original pricing example.

```sh
python -m pip install -r requirements.txt
python verify.py
python price_bid.py --incremental-cost 12000 --eligible 1000 --ceiling 100
python funding_ceiling_figure.py
```

The example divides $12,000 across 1,000 eligible children. At $100 per completion, the required local gain is 12 percentage points. The last command draws the funding comparison above.

<details>
<summary>Rebuild the grouped analysis and the original chart</summary>

Use a separate checkout if you want to compare regenerated tables with the originals.

```sh
python analyze.py
python trial_extension.py
python grant_model.py
python verify.py
python figure.py
```

To rebuild the grouped inputs or repeat the mixed-model comparison, use `python prepare_data.py` or `python audit_interval.py`, respectively. Each checks the downloaded endline file’s SHA-256. [Methods and source correction](METHODS.md) · [Original budget grid](results/budget.csv) · [Original pricing chart](results/budget-threshold.png) · [Trial and appendices](https://www.povertyactionlab.org/sites/default/files/research-paper/Improving%20immunisation%20coverage%20in%20rural%20India.pdf)

</details>

Banerjee, Duflo, Glennerster, Kothari and their partners conducted the Rajasthan trial. I chose the funding question and camp-only comparison and take responsibility for the final model assumptions, statistical verification and funding judgment. AI tools helped with Python scaffolding and drafting under my review.
