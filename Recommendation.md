# Utility recommendation: washing-machine insights

**Decision.** Pilot per-wash feedback from **directly metered** washers. Do not use the current aggregate-only model for automated washer alerts, billing, or savings claims.

**Opportunity.** In four REFIT homes, a one-minute rule found **1,655** washer events. Median estimated energy per event ranged from **0.33 to 0.68 kWh**. Show each customer per-wash kWh against **their own recent baseline** and invite them to try a suitable eco or lower-temperature programme or combine partial loads. REFIT does not record settings or load size, so no particular wash can be called wasteful from these data.

**Measure success.** Randomize reliably submetered homes to receive feedback or ordinary reporting after a baseline period. During a common follow-up, compare **washer kWh per completed wash** and **total washer kWh per household**. Track washes per week to detect rebound; report exclusions for gaps and quality flags. Treat engagement as secondary to measured energy change.

**Suitable use and limits.** Aggregate-only disaggregation is suitable for **research**, not individual customer messages. On unseen homes, the best model had **0.277 active-minute F1** and **20.4 W MAE**; always-off had **9.6 W MAE** because **96.85%** of minutes were inactive. Other appliances resemble washer peaks; missing intervals, forward-filled readings, and discrepancy flags weaken labels. Homes differ in machines and routines. Before applying UK findings in India, validate on **local paired aggregate and washer readings** and check appliance mix, wash habits, tariffs, water conditions, and recording quality.

**At 15- or 30-minute resolution.** Averaging would smooth heating and spin peaks, blur starts and ends, and mix concurrent loads. Whole-wash energy might still be approximated if fully observed, but counting washes and attributing energy to the washer would be less reliable. Re-evaluate the model at the coarser resolution.

*Evidence: [`RESULTS.md`](RESULTS.md), [`DATA.md`](DATA.md), and the notebooks linked from [`README.md`](README.md).*
