cat > labs/08/README.md << 'EOF'
# Lab 08 · Task 8: Our dataset at the World Café

Team project: [Cinema Visits in Germany (2001–2025)](https://github.com/chaymaeloukili/data-integration-projekt)

## Pull requests
| | PR | What |
|---|---|---|
| My PR | [#63](https://github.com/chaymaeloukili/data-integration-projekt/pull/63) | Combined dataset: I added the profile (step 2), together with Hafssa, who built the join |
| Reviewed by me | [#62](https://github.com/chaymaeloukili/data-integration-projekt/pull/62) | requirements.txt and .gitignore, tested locally with `git status` |
| Reviewed by me | [#41](https://github.com/chaymaeloukili/data-integration-projekt/pull/41) | Q3 cleaning log and 7th rule, ran the script |

## Pitch: Integration
**What we did:** We join four sources on the key `year`: FFA tickets (Q3), Destatis population (Q6), the FFA average ticket price and our timeline. Every `merge()` uses `validate="one_to_one"`, `indicator=True` and `how="outer"`, so no year is counted twice or lost.

**One number:** 4 joins, each 25 of 25 years matched (`both`), 0 left over on either side, because all cleaned sources cover 2001–2025.

**One problem:** The timeline has 118 rows, several per year (1:n). Joined directly, the tickets would be counted twice. So we keep one FFA reason per year and count the other clues (`n_clues`). We also aligned units (tickets in millions, population in persons) and use only Destatis for the population.

## Pitch: The dataset
**What we did:** One row is one year in Germany, 2001–2025: 25 rows × 12 columns with tickets, population, tickets per capita, ticket price and the FFA reason. Every source has a README and every column is in the data dictionary. Three scripts rebuild everything from the raw data.

**One number:** 0 missing values. In 2001, every person went to the cinema 2.16 times on average, in 2020 only 0.46 times (Covid).

**One problem:** The population has breaks because of the censuses in 2011 and 2022 (2011: −1.4 million persons by recount), so tickets per capita rises slightly without more cinema visits.
EOF