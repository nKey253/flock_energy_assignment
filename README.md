# REFIT washing-machine analysis

This folder documents three executed notebooks in the repository root:

- [`REFIT_Washing_Machine_Exploratory_Analysis.ipynb`](../REFIT_Washing_Machine_Exploratory_Analysis.ipynb): one-minute washing-machine use in Houses 2, 3, 5, and 6, including quality checks, cycle detection, timing, and plots.
- [`REFIT_Washing_Machine_Disaggregation.ipynb`](../REFIT_Washing_Machine_Disaggregation.ipynb): aggregate-to-washer power estimation across all 19 eligible homes, using an always-off baseline, histogram gradient boosting, random forest, and degree-2 polynomial ridge regression. It also contains a clearly separate summary of the ARIMA forecast.
- [`REFIT_Washing_Machine_ARIMA.ipynb`](../REFIT_Washing_Machine_ARIMA.ipynb): a separate one-step-ahead ARIMA forecast of House 2 washer power from its **own prior readings**. This is not an aggregate-to-washer disaggregation model.

The remaining files are [`DATA.md`](DATA.md) for provenance and quality, [`RESULTS.md`](RESULTS.md) for findings, and [`Recommendation.md`](Recommendation.md) for a short utility-facing conclusion. Figures copied from the executed notebooks are in [`figures/`](figures/).

## Setup and run

1. Place the **official cleaned REFIT** files under `CLEAN_REFIT_081116/` at the repository root, with names such as `CLEAN_House2.csv`. Keep `CLEAN_READ_ME_081116.txt` alongside them. The notebooks use these cleaned CSVs, not `REFIT_RAW_081116/` or the separately produced House 1 parquet.
2. Use Python 3 with `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `jupyter`, `nbformat`, and an IPython kernel. The recorded run used pandas 2.3.3 and scikit-learn 1.7.2. The cleaned CSV directory is about 6.5 GB; allow enough disk space and memory to read it in chunks.
3. Start from the **repository root** (`/home/nkey/flock` in this workspace). Open either notebook in JupyterLab and run all cells, or run:

   ```bash
   jupyter nbconvert --to notebook --execute --inplace REFIT_Washing_Machine_Exploratory_Analysis.ipynb
   jupyter nbconvert --to notebook --execute --inplace REFIT_Washing_Machine_Disaggregation.ipynb
   jupyter nbconvert --to notebook --execute --inplace REFIT_Washing_Machine_ARIMA.ipynb
   ```

The notebooks are self-contained and display their tables and plots. They do not require a saved model file or a network service. The disaggregation notebook processes 19 large CSVs and takes longer than the EDA notebook.

## Key assumptions and preprocessing decisions

- `Unix` supplies the UTC time axis; UK local time is used only for calendar analysis and plot labels. Source rows are grouped into **one-minute mean watts**. Empty minutes remain missing rather than becoming zero.
- Washing-machine channels follow the official data README. House 4 has two labelled washing machines and their channels are summed for the model target. Separately labelled washer-dryer channels are excluded.
- EDA declares a minute active at **≥20 W**, joins at most **15 observed low-power minutes**, then retains candidate events of **30–240 minutes** with a peak **≥200 W**. A missing minute always breaks a candidate.
- Disaggregation uses only household aggregate features at inference; cleaned washer readings are supervised labels and evaluation ground truth. It requires a complete centred **31-minute aggregate window** and a known target minute, so it is an **offline** study with up to 15 minutes of future context.
- `Issues=1` minutes are reported, not filtered. The official cleaning already forward-filled some appliance values and replaced IAM readings above 4,000 W with zero. Those changes cannot be reversed from the cleaned files.

## Validation design and trade-offs

The model split is by **whole household**: 13 training homes (1–11, 13, 15), three validation homes (16–18), and three untouched test homes (19–21). This prevents windows from the same home's time series entering both training and evaluation. Training uses an activity-enriched sample of 386,644 minutes; validation and test use every usable minute. Validation selects the boosted probability cutoff and the random-forest/polynomial watt cutoffs by active-minute F1. Test metrics are reported once on 1,870,125 pooled minutes.

The separate ARIMA notebook chooses House 2's longest continuous observed minute run, fits on its first 14 days, selects among three predeclared orders on the next 3 days, and tests on the remaining 4,244 minutes. Its one-step predictions use the **previous actual washer reading**. Its metrics therefore cannot be compared directly with the household-heldout, aggregate-only disaggregation scores.

The enriched training sample helps models see rare washer activity but distorts the natural off prevalence; validation cutoffs partly address this. Centred aggregate windows improve offline context but cannot be used unchanged for real-time alerts. Always-off is a strong MAE baseline because only **3.15%** of test minutes are active at ≥20 W. The notebooks report MAE, RMSE, active precision/recall/F1, and predicted-to-actual energy ratio so detection and power error are not confused.

## AI tools used

OpenAI Codex assisted with notebook code, analysis text, figure generation from notebook outputs, and these documents. The numerical values here were transcribed from executed notebook outputs; no generative model was used as the appliance-disaggregation estimator. The results should be independently reviewed before use in a customer product or formal publication.

## Possible improvements

1. Audit raw sensor records and `Issues` periods, then quantify how retaining or excluding flagged intervals changes results.
2. Tune cycle rules against manually labelled washes and report sensitivity to thresholds and gap length.
3. Train on more naturally sampled negatives or calibrate predicted watts on validation data; evaluate event-level precision/recall and energy error as well as minute-level scores.
4. Test past-only features for a deployable model and validate on new homes, including locally labelled homes in India.

The [official cleaned-data README](../CLEAN_READ_ME_081116.txt) describes source cleaning, channel labels, licensing, and the REFIT citation.
