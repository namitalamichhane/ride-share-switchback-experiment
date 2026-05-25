# Ride-Share Dynamic Pricing: Switchback Experiment Simulation

**Tools:** Python · Pandas · Statsmodels · Matplotlib  
**Data:** Chicago TNC Open Dataset (City of Chicago Data Portal, 500K+ trips)  
**Concepts:** Causal Inference · Switchback Testing · Fixed-Effects Regression · Price Elasticity · Network Interference

---

## The Problem

Standard A/B tests break in ride-sharing marketplaces. If Passenger A gets a cheaper price than Passenger B for the same route, they compete for the same drivers — one group's experience directly contaminates the other's. This is called **network interference** and it makes user-level randomization invalid.

---

## The Solution: Switchback Testing

Instead of splitting users, you split time. The entire city runs the new pricing algorithm for one hour, reverts to baseline the next, then switches again. Treatment and Control never overlap — eliminating network interference entirely.

---

## What This Project Does

1. Downloads 500K+ real Chicago ride-share trips from the city's open data portal
2. Aggregates raw trips into market-level metrics per neighbourhood per hour
3. Assigns treatment and control windows using **stratified randomization** balanced across hour-of-day and weekday/weekend strata
4. Removes transition hours to handle **carryover effects** between pricing windows
5. Injects **synthetic 1.5x surge pricing** in Treatment hours using published price elasticity estimates, since historical data contains no real surge manipulation
6. Models how demand and supply respond to the price change using elasticity assumptions from ride-share literature
7. Runs **fixed-effects regression** with cluster-robust standard errors controlling for hour-of-day, day-of-week, and neighbourhood
8. Compares naive estimate vs corrected estimate to demonstrate the cost of ignoring confounding
9. Conducts **carryover sensitivity analysis** to stress-test result robustness across burn-in window sizes

---

## Key Design Decisions and Why

**Why stratified randomization instead of simple random assignment?**  
Pure random assignment risks accidentally clustering weekends or rush hours into one group, making the algorithm look better or worse purely due to natural demand cycles. Stratification guarantees balance.

**Why synthetic surge injection?**  
Historical Chicago data contains real fares that were never manipulated by a surge algorithm. Labelling hours as Treatment without changing prices means the treatment was never real — any result would just reflect natural hour-to-hour variation. Synthetic injection makes the treatment actually happen.

**Why fixed effects instead of a simple mean comparison?**  
The naive comparison showed Treatment hours had lower utilization than Control — the opposite of what we found after controls. Rush hours, busy neighbourhoods, and weekend patterns were confounding the raw numbers. Fixed effects strips all of that out to isolate the pure pricing effect.

**Why cluster-robust standard errors?**  
All neighbourhoods within the same hour block share the same treatment assignment. Standard errors that ignore this correlation underestimate uncertainty. Clustering at the time-block level gives honest confidence intervals.

---

## Result

After applying synthetic 1.5x surge pricing and controlling for temporal and geographic confounders:

- **Average fare increased by $5.65** in Treatment hours
- **Driver utilization decreased by 0.22 units** in Treatment hours
- Both results statistically significant (p < 0.001)

**What this means:** Surge pricing attracts more drivers into the market faster than it pushes riders away. Supply response (+4%) outpaced demand reduction (-6%), leaving each individual driver less busy despite earning more per trip. Surge pricing improves driver earnings but reduces driver efficiency — a classic marketplace trade-off.

---

## Limitations

**Carryover effect (partially mitigated)**  
The market doesn't reset instantly when pricing changes. A burn-in buffer drops the first hour after each switch. Because public data is pre-aggregated hourly, a precise 15-minute buffer used in production systems is not possible here.

**High variance and small effective sample size (acknowledged)**  
After burn-in removal only 17 usable time blocks remain. The carryover sensitivity check shows results are unstable below 15 blocks. A longer observation window is required before drawing firm conclusions.

**Synthetic elasticity assumptions (acknowledged)**  
Demand elasticity (-0.6) and supply elasticity (+0.4) are derived from Cohen et al. (2016) and Hall et al. (2019). Results are sensitive to these assumptions. A robustness check varying elasticity between -0.4 and -0.8 is recommended.

**User behavioural adaptation (cannot be simulated)**  
In a live experiment riders may learn to wait out surge windows, inflating Control-period demand. Detecting this requires session-level app data not available in the public dataset.

---

## What a Production Version Would Add

- Minute-level timestamps for precise 15-minute burn-in buffers
- Real surge multiplier data instead of synthetic injection
- App session data to detect user gaming behaviour
- Power analysis before launch to determine minimum experiment duration
- Elasticity robustness check across literature estimate ranges
- Multiple cities running simultaneously as replication checks

---

## Project Structure

```
├── switchback_experiment.ipynb  
└── README.md                    
```
