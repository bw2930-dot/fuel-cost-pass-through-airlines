# Fuel Cost Pass-Through in U.S. Airlines

**A quantitative research project by Binyu Wang**  
M.A. candidate in Quantitative Methods in the Social Sciences, Columbia University  
GitHub: [@bw2930-dot](https://github.com/bw2930-dot)

## Research question

How much of a jet-fuel cost increase is reflected in U.S. domestic airline fares? Do these pricing responses vary by route distance or carrier size?

## Project overview

This study examines U.S. domestic airline markets from 2015 to 2025. I combined U.S. Department of Transportation DB1B Market data with jet-fuel spot prices from the U.S. Energy Information Administration, then analyzed how lagged fuel prices relate to average fares and revenue per passenger mile (yield).

The analysis uses approximately 5.8 million ticket-market observations. I cleaned and joined the source data and constructed measures for fare, yield, route distance, passenger volume, and carrier group. I estimated panel regressions with market and time controls, tested interactions by route distance and Top 5 carrier status, and used a difference-in-differences specification to examine selected fuel-shock quarters.

## Key findings

- **Average fares:** Higher lagged jet-fuel prices were positively and significantly associated with average fares in the baseline fixed-effects model.
- **Yield:** The positive association with revenue per passenger mile was smaller and less consistent across specifications.
- **Carrier size:** The estimates did not show a statistically significant difference in pass-through between the five largest carriers and other carriers.
- **Route distance:** Longer routes had higher average fares. In the extended yield model, the fuel-price association with revenue per mile weakened as route distance increased, so distance patterns differed by price measure.
- **Sudden fuel shocks:** The difference-in-differences estimates did not identify statistically significant immediate fare or yield responses during the selected shock quarters.

## Interpretation and limitations

Overall, the findings are consistent with gradual, partial fuel-cost pass-through, with route characteristics shaping the pattern. The shock estimates are less conclusive: the quarterly indicator captures when selected fuel shocks occurred, not their size. I therefore treat the difference-in-differences results as a limited robustness check rather than definitive causal proof.

The repository currently presents the project narrative only. The underlying datasets and analysis scripts are not included.

## Methods and tools

Python · Stata · Data cleaning and merging · Panel regression · Fixed effects · Interaction models · Difference-in-differences

---

Based on my undergraduate thesis, *Fuel Cost Pass-Through in U.S. Airlines Using Panel Data*. Results are reported within the scope and limitations of the thesis models and data.
