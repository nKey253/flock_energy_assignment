# Washing-machine results and interpretation

All numbers and figures below come from the executed [EDA](../REFIT_Washing_Machine_Exploratory_Analysis.ipynb) and [disaggregation](../REFIT_Washing_Machine_Disaggregation.ipynb) notebooks. [`DATA.md`](DATA.md) gives source coverage, missingness, and quality caveats.

## 1. Exploratory analysis at one-minute resolution

**Homes:** 2, 3, 5, and 6. **Cycle rule:** a minute is active when mean washer power is **≥20 W**. Join active minutes across at most **15 completely observed low-power minutes**; a missing minute splits the sequence. Keep first-to-last-active spans of **30–240 minutes** whose observed minute peak is **≥200 W**. Estimated event energy is the sum of one-minute mean watts over the span divided by 60,000 (kWh). This is a heuristic for operating events, not labelled programme completion.

| House | Detected events | Median duration | Median peak | Median estimated energy |
|--:|--:|--:|--:|--:|
| 2 | 320 | 97.0 min | 2,201 W | 0.62 kWh |
| 3 | 629 | 66.0 min | 2,026 W | 0.56 kWh |
| 5 | 594 | 51.5 min | 2,129 W | 0.33 kWh |
| 6 | 112 | 129.0 min | 2,151 W | 0.68 kWh |
| **Total** | **1,655** | | | |

### Plot 1 — when washes start

![Exposure-adjusted cycle starts by UK-local hour and weekday](figures/usage_timing.png)

The highest average start rate across the four homes is at **10:00 UK local time**, and **Saturday** has the highest average weekday rate. The plots divide counts by observed hour/day exposure, accounting for differing recording coverage. Home-specific profiles differ, and four homes do not establish a population-wide schedule.

### Plot 2 — representative 24-hour trace

![House 2 household aggregate and washer power on a representative day](figures/representative_day.png)

The highlighted House 2 event lasts **94 minutes** and uses about **0.62 kWh**. The aggregate rises with some washer peaks but also includes unrelated loads. The upper trace alone does not identify washer power.

### Plot 3 — detected cycles

![Two one-minute House 2 washer-cycle traces](figures/detected_cycles.png)

Tall heating peaks and quieter phases occur within the same detected event. Joining short, observed low-power pauses makes the rule more plausible than treating each peak as a separate wash. It can still merge back-to-back washes or split programmes with longer pauses.

### Plot 4 — cross-house comparison

![Detected-cycle duration and estimated energy by house](figures/cycle_comparison.png)

Median estimated energy spans **0.33–0.68 kWh** across these homes, and both duration and energy vary within homes. House 6's higher median is not proof of inefficiency: programme, machine, laundry load, household routine, missingness, and the event heuristic all differ.

## 2. Aggregate-to-washer disaggregation

**Prediction target:** the centre minute's cleaned washing-machine watts. **Input:** only the matching home's aggregate watts and rolling features over a centred **31-minute** window. The washer channel is a supervised training label and test ground truth, never an inference input. House 4's two washer channels are summed. The full 19-home split and periods are in [`DATA.md`](DATA.md).

**Validation design:** train on 13 whole homes (1–11, 13, 15), choose cutoffs on validation homes 16–18, then evaluate once on unseen test homes 19–21. The split prevents the same home's overlapping time windows from appearing in both fitting and evaluation. Fitting uses **386,644** activity-enriched sampled minutes; validation and test are unsampled. The pooled test has **1,870,125 usable minutes**, of which only **3.15%** have actual washer power ≥20 W. Each model is evaluated on the same test rows.

**Compared methods:** always-off predicts 0 W; histogram gradient boosting has an activity classifier plus conditional watt regressor; an 80-tree random-forest regressor and degree-2 polynomial ridge regression predict watts directly. On validation, the best active-F1 cutoffs were **0.775 probability** (boosting), **500 W** (forest), and **600 W** (polynomial). Those cutoffs were fixed before test scoring.

| Method | Test MAE | Test RMSE | Active precision | Active recall | Active F1 | Predicted / actual energy |
|:--|--:|--:|--:|--:|--:|--:|
| Always off | **9.6 W** | **117.8 W** | 0.000 | 0.000 | 0.000 | 0.00 |
| Boosted | 20.4 W | 161.0 W | 0.267 | 0.288 | **0.277** | 1.65 |
| Random forest | 23.2 W | 162.5 W | 0.147 | 0.081 | 0.105 | 1.91 |
| Polynomial regression | 29.1 W | 170.0 W | 0.119 | 0.098 | 0.108 | 2.49 |

MAE is mean absolute one-minute power error, measured in watts. RMSE penalizes large errors more heavily. Precision asks what fraction of predicted active minutes were truly active; recall asks what fraction of truly active minutes were found. F1 balances those two. The energy ratio compares total predicted with actual one-minute energy; 1 would be unbiased in aggregate, although individual errors could still cancel.

Because the washer is inactive in about **96.85%** of test minutes, always-off has the lowest MAE despite having **zero recall**. Boosting is the strongest activity detector of the three learned methods, but its F1 of 0.277 means missed use and false alarms remain common. All learned methods overpredict total washer energy, and none beats always-off on MAE or RMSE. The result should not be presented as reliable per-customer appliance metering.

| Held-out home | Boosted active F1 | Forest active F1 | Polynomial active F1 |
|--:|--:|--:|--:|
| 19 | 0.440 | 0.025 | 0.020 |
| 20 | 0.222 | 0.158 | 0.153 |
| 21 | 0.185 | 0.134 | 0.136 |

The drop from House 19 to Houses 20–21 shows that transfer between households is a central difficulty, not simply the choice of a pooled threshold.

### Plot 5 — actual versus predicted on test data

![Held-out House 19 aggregate and actual versus predicted washer power for each model](figures/model_predictions.png)

The displayed day was selected **after evaluation** because it had the highest actual washer energy among House 19's usable days; it did not affect fitting or validation. Real washer peaks are missed or shifted, while other aggregate changes sometimes produce predicted washer peaks. The forest and polynomial cutoffs suppress much low-power use while allowing some false high-power estimates.

## Failure analysis and limits

1. **Overlapping signatures:** kettle, dishwasher, dryer, heater, and washer heating peaks can resemble one another in the aggregate. An aggregate rise does not reveal which appliance caused it.
2. **Low-power washer phases and simultaneous loads:** filling and spinning can be hidden by background demand, causing misses or incorrect event timing.
3. **Data quality and distribution shift:** long gaps, source forward filling, and `Issues` flags weaken labels. Different machines and routines make a model trained on one set of homes generalize poorly to others.
4. **Offline context:** centred features use up to 15 minutes *after* the predicted minute; the reported metrics do not measure a real-time system.

The [utility-facing recommendation](Recommendation.md) describes a realistic use case, how to test it, UK-to-India transfer, and the effect of coarser smart-meter intervals.

## 3. Separate ARIMA one-step forecasting experiment

The [ARIMA notebook](../REFIT_Washing_Machine_ARIMA.ipynb) asks a **different question**: predict the next House 2 washer-power minute from its **own past washer readings**. It uses the longest continuous one-minute run (28,724 minutes, May 2014), chronologically split into 14 training days, 3 validation days, and 4,244 test minutes. Validation MAE selected **ARIMA(1,0,0)** over predeclared `(2,0,0)` and `(1,0,1)` alternatives. No parameters were fitted on validation or test data.

The selected model uses one autoregressive lag, no differencing, no moving-average lag, and a fitted constant. Its **training-only** estimates were constant **20.4409 W**, AR(1) coefficient **0.9486**, and innovation variance **3,319.0825 W²**; fitting converged (AIC **220,652.7**). At each validation/test minute the one-step forecast is conditioned on the **previous actual washer reading**, not the current or future reading. This requirement is the key reason it is a separate forecasting task.

| One-step method | Test MAE | Test RMSE | Active F1 (≥20 W) |
|:--|--:|--:|--:|
| Always off | 13.5 W | 145.6 W | 0.000 |
| Previous-minute persistence | **3.5 W** | 54.9 W | 0.930 |
| ARIMA(1,0,0) | 4.8 W | **54.0 W** | 0.930 |

![Actual and one-step predicted House 2 washer power on a held-out day](figures/arima_forecast.png)

Both ARIMA and persistence follow an ongoing wash closely but can lag an unexpected start or sharp heating change. Persistence has the lower MAE; ARIMA slightly lowers RMSE. Their high F1 reflects **one-minute-ahead prediction with the previous actual washer reading available**, plus strong temporal persistence in the selected period. These scores must not be presented as improvements over the aggregate-only disaggregation models, which cannot observe the washer at inference time and were tested on unseen households.
