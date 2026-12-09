# Data coverage, cleaning, and quality

## Source and channel coverage

The analysis reads the **official cleaned REFIT** CSVs in `CLEAN_REFIT_081116/`. The supplied [`CLEAN_READ_ME_081116.txt`](../CLEAN_READ_ME_081116.txt) says REFIT contains 20 monitored homes, numbered 1–21 with House 14 skipped, at roughly eight-second resolution. The initial appliance list identifies a washing-machine channel in **19 homes**. House 12 has none. House 4 has **two** washing-machine channels (`Appliance4` and `Appliance5`), which are summed for its model target only when both readings are available. Channels labelled *Washer Dryer* are excluded.

Exploratory work uses Houses **2, 3, 5, 6**. The model uses all 19 eligible homes: train **1–11, 13, 15**; validation **16–18**; test **19–21**. The notebook's reported full-file spans and model usability are below. Percent usable is relative to all clock minutes between each file's first and last timestamp; model usability also requires a complete centred 31-minute aggregate window and a washer target.

| Home | Split | Full-file period (UK local dates) | Usable minutes | Usable % | `Issues` minutes % among usable |
|--:|:--|:--|--:|--:|--:|
| 1 | Train | 09 Oct 2013 – 10 Jul 2015 | 783,211 | 85.1 | 2.1 |
| 2 | Train | 17 Sep 2013 – 28 May 2015 | 655,971 | 73.8 | 2.0 |
| 3 | Train | 25 Sep 2013 – 02 Jun 2015 | 771,788 | 87.2 | 7.7 |
| 4 | Train | 11 Oct 2013 – 07 Jul 2015 | 767,713 | 84.1 | 3.1 |
| 5 | Train | 26 Sep 2013 – 06 Jul 2015 | 822,880 | 88.1 | 8.4 |
| 6 | Train | 28 Nov 2013 – 28 Jun 2015 | 687,857 | 82.7 | 2.1 |
| 7 | Train | 01 Nov 2013 – 08 Jul 2015 | 760,531 | 86.1 | 4.6 |
| 8 | Train | 01 Nov 2013 – 11 May 2015 | 706,566 | 88.4 | 1.7 |
| 9 | Train | 17 Dec 2013 – 08 Jul 2015 | 682,697 | 83.5 | 2.4 |
| 10 | Train | 20 Nov 2013 – 30 Jun 2015 | 729,680 | 86.3 | 1.9 |
| 11 | Train | 03 Jun 2014 – 30 Jun 2015 | 495,957 | 87.8 | 1.9 |
| 13 | Train | 17 Jan 2014 – 31 May 2015 | 506,219 | 70.5 | 3.9 |
| 15 | Train | 17 Dec 2013 – 08 Jul 2015 | 694,344 | 85.0 | 1.6 |
| 16 | Validation | 10 Jan 2014 – 08 Jul 2015 | 636,774 | 81.3 | 1.0 |
| 17 | Validation | 06 Mar 2014 – 19 Jun 2015 | 626,267 | 92.5 | 4.3 |
| 18 | Validation | 07 Mar 2014 – 24 May 2015 | 596,696 | 93.5 | 5.8 |
| 19 | Test | 06 Mar 2014 – 20 Jun 2015 | 620,641 | 91.6 | 3.9 |
| 20 | Test | 20 Mar 2014 – 23 Jun 2015 | 617,786 | 93.2 | 1.6 |
| 21 | Test | 07 Mar 2014 – 10 Jul 2015 | 631,698 | 89.6 | 5.4 |

Exact first and last **minutes** appear in the executed disaggregation notebook's period table. The EDA notebook's four-home table uses a less restrictive definition—an observed washer minute—so its observed counts are higher than the model's usable counts for the same homes.

## Exploratory coverage and off time

| Home | Clock minutes | Observed washer minutes | Missing minutes | Missing intervals | Longest interval | Exact zero among observed | Off ≤5 W among observed |
|--:|--:|--:|--:|--:|--:|--:|--:|
| 2 | 889,078 | 670,164 | 218,914 | 818 | 1,488.6 h | 94.4% | 94.6% |
| 3 | 885,095 | 784,402 | 100,693 | 798 | 998.4 h | 93.1% | 94.2% |
| 5 | 933,593 | 846,373 | 87,220 | 1,803 | 207.6 h | 52.1% | 91.3% |
| 6 | 831,480 | 704,709 | 126,771 | 1,774 | 805.3 h | 97.4% | 98.1% |

An *interval* is a run of consecutive minutes without a usable washer reading; its length is reported in clock time. The off percentages exclude missing minutes. House 5 has a large gap between exact zero and ≤5 W because of low standby readings; calling all nonzero minutes active would be misleading. The long gaps are material, especially for usage-rate comparisons. The source README notes collection outages, including a notable period in February 2014.

## What was cleaned and what the notebooks did

The **official cleaned release** corrected UK daylight-saving time, reassigned some appliance-channel sections after sensor moves or resets, forward-filled NaNs in recorded individual-appliance readings, and replaced individual-appliance spikes **greater than 4,000 W with zero**. The source `Issues` flag is 1 when the sum of submeter readings exceeds household aggregate. The README warns that such cases should be discarded or at least noted. Its raw-database Part 1 represented unavailable sensors with zero, while Part 2 used NaN; the notebooks analyse only the cleaned release and do not reconstruct those raw distinctions.

The notebooks then:

1. Read `Unix`, `Aggregate`, the relevant washer channel(s), and `Issues` in chunks. `Unix` is the UTC time axis, converted to `Europe/London` for hour/day views.
2. Group source rows by UTC minute and compute **mean watts** for aggregate and washer. They reindex to a complete minute grid; a minute with no usable source rows remains missing. EDA also keeps each minute's washer maximum for event peak checks.
3. Use missing minutes as hard event boundaries in EDA. For modelling, discard a centre minute if any aggregate minute in its centred 31-minute feature window or its washer label is missing. No values are interpolated across outages.
4. Retain and report `Issues` minutes. The flag is not an input feature. Predicted model watts are clipped to **0–4,000 W**, consistent with the cleaned IAM range; this does not remove problematic observed labels.

## Remaining concerns

- Forward filling in the official cleaned data can make a recorded minute look observed even if an appliance monitor did not update. A missing-minute count therefore does **not** capture every sensor-quality issue.
- The source sensors are not perfectly synchronized. Aggregate and IAM peaks may differ within an eight-second polling interval, contributing to `Issues` flags and label noise.
- Even though only 2.0–8.4% of observed minutes in the four EDA homes are flagged, **most detected cycles contain at least one flagged minute**: 310/320 (House 2), 617/629 (House 3), 560/594 (House 5), and 110/112 (House 6). Cycle energy estimates should be treated as approximate.
- The official cleaning can turn an outlier into zero; a zero in the cleaned data is not always proof of true appliance-off state. The notebooks do not attempt to undo this without raw-event validation.
- Appliance labels can change over time and household equipment differs. The source appliance list records at least one washing-machine channel change (House 13). Local validation is needed before using the labels for a customer product.

See [`RESULTS.md`](RESULTS.md) for the event rule, model metrics, and plot interpretations.

## Separate ARIMA forecast period

The [ARIMA notebook](../REFIT_Washing_Machine_ARIMA.ipynb) uses House 2 `Appliance2` only. It selects the longest **consecutive** observed one-minute run by completeness: **08 May 2014 14:17 to 28 May 2014 13:00 UTC**, 28,724 minutes. The first 20,160 minutes are training data, the next 4,320 are validation, and the final 4,244 are test. No gap is interpolated inside the selected run. One-step forecasts use prior **observed washer** values, unlike aggregate-only disaggregation. The official forward filling still limits how independent adjacent readings really are.
