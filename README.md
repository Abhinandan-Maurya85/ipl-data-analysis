# IPL Data Analysis

Exploratory data analysis on real Indian Premier League (cricket) data —
636 matches and 150,460 ball-by-ball deliveries, IPL 2008–2017 seasons.

Identifies the highest run scorers (overall and per season) and compares
batting performance — average and strike rate — across seasons for the
league's top players.

## Project structure
```
ipl-data-analysis/
├── data/
│   ├── matches.csv        # match-level results, 636 rows
│   └── deliveries.csv     # ball-by-ball data, 150,460 rows
├── src/
│   └── ipl_analysis.py    # the analysis script
├── outputs/
│   ├── ipl_chart_top_scorers.png
│   ├── ipl_chart_season_trend.png
│   ├── ipl_chart_strike_rate_heatmap.png
│   └── ipl_insights_summary.txt
└── requirements.txt
```

## Setup & run
```bash
pip install -r requirements.txt
cd src
python3 ipl_analysis.py
```
This regenerates everything in `outputs/`.



## Methodology
1. **Load** match-level and ball-by-ball CSVs.
2. **Preprocess** — map each delivery to its match's season; flag legal
   deliveries (excluding wides/no-balls) for accurate strike-rate math.
3. **Aggregate** — total runs per batsman, top scorer per season, and
   season-by-season batting average / strike rate for the top 5 all-time
   run scorers.
4. **Visualize** — bar chart of top scorers, season-by-season run trend
   lines, and a strike-rate heatmap across seasons.

## Sample findings (from this run)
The top 5 all-time run scorers in this dataset are SK Raina, V Kohli,
RG Sharma, G Gambhir, and DA Warner. Virat Kohli's 973 runs in the 2016
season is the single highest seasonal total recorded. Even the most
consistent run-scorers show significant season-to-season variation in
both volume and strike rate — form isn't constant, even at the top.

## Tech stack
Python, Pandas, NumPy, Matplotlib, Seaborn
