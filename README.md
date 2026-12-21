# Analysing Pharmaceutical Sales Data

Exploratory data analysis of daily pharmaceutical sales (2014–2019) using Python, Pandas, and Matplotlib.

Project URL: https://roadmap.sh/projects/pharmaceutical-sales-data

## Dataset
- Source: Kaggle (`salesdaily.csv`)
- Coverage: 2,106 daily records across 8 ATC drug categories (`M01AB`, `M01AE`, `N02BA`, `N02BE`, `N05B`, `N05C`, `R03`, `R06`).
- Note: The dataset aggregates drugs into ATC categories rather than listing individual brand names.

## Key Findings
1. **Total sales by ATC category:** `N02BE` leads by a wide margin (`63,005.40`), followed by `N05B` (`18,645.74`), `R03` (`11,608.82`), `M01AB` (`10,600.94`), `M01AE` (`8,204.62`), `N02BA` (`8,172.21`), `R06` (`6,107.82`), and `N05C` (`1,249.96`).
2. **Highest total sales:** `N02BE` has the highest total sales (reported at the ATC category level since brand names are not included).
3. **Top 3 in January 2015, July 2016, September 2017:** [fill in your Cell 3 results]
4. **Most frequently sold in 2017:** [fill in your Cell 4 result — category and number of days sold]
5. **Highest average daily sales:** `N02BE` ([fill in your Cell 5 daily average])
6. **Seasonality of respiratory drugs (`R03`):** Yes — sales peak in the colder months (October–February, highest in December at nearly 8 units/day) and drop sharply in summer (July: 2.96, August: 3.10 units/day).

## How to Run
1. Install dependencies: `pip install pandas matplotlib jupyter`
2. Open and run `analysis.ipynb` with `data/salesdaily.csv` in place.