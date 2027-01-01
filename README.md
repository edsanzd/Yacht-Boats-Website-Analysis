# What makes a boat ad get more views?

Analysis of 9,136 boat ads from an online boat marketplace, with Python (pandas, scikit-learn) and Tableau.

**Interactive story:** [Yacht & Boats Website Analysis on Tableau Public](https://public.tableau.com/views/YachtBoatsWebsiteAnalysis/YachtandBoatsaleswebsiteAnalysis)

## Context

Nearly New Nautical is a website where people sell new and used boats. The marketing team is preparing a weekly newsletter to help sellers get more views on their ads, and asked for an analysis of recent data.

## Key questions

- Where are the boats listed, and does the country matter?
- Do cheaper or more expensive boats get more views?
- Are there groups of boats with different characteristics, and do they get different numbers of views?

## Key findings

- **Cheaper boats get more views.** The median falls from 146 views for boats under €50,000 to 87 for boats at €200,000 and more. The difference remains without Swiss ads (127 against 85).
- **But price explains little.** On log scales, a boat that costs 10 times more gets about 28% fewer views, but price explains only about 7% of the variation (R² = 0.07).
- **Switzerland stands out.** Boats listed there get a median of 273 views, against 74–127 in the other countries with more than 100 ads.
- **Three groups of boats.** K-means on size, year built and price finds older, lower-priced boats, newer, smaller boats and larger, more expensive boats. Their median views are 138, 118 and 90. The two cheaper groups have a similar price, but the older boats get more views, so price is not the only factor.

Medians are used throughout because views and prices are strongly skewed.

## Data

- **Source:** [Boat Sales dataset on Kaggle](https://www.kaggle.com/datasets/karthikbhandary2/boat-sales), licence [CC0: Public Domain](https://creativecommons.org/publicdomain/zero/1.0/).
- **Original data:** 9,888 ads with price (in EUR, CHF, GBP or DKK), boat type, manufacturer, condition and fuel, year built, length, width, material, location and views in the last 7 days.
- **Prepared data:** 9,136 ads. Prices are converted to euros with the 2021 average ECB reference rates. Ads without a recognisable country, without a year built, without length or width, or with implausible dimensions are removed.
- **Size:** length × width, in m². It is the area of the rectangle around the boat, not its real surface.

## Repository structure

```
├── data/
│   ├── raw/boat_data.csv                 Original Kaggle data
│   └── processed/
│       ├── boats_clean.csv               Prepared data
│       └── boats_clustered.csv           Prepared data with the k-means group of each ad
├── notebooks/
│   ├── 01_data_preparation.ipynb         Cleaning, price conversion, country and size
│   ├── 02_views_analysis.ipynb           Views by country and price, correlations, log-log regression
│   └── 03_clustering.ipynb               Feature scaling, choice of k, k-means and views by group
├── requirements.txt
└── README.md
```

## How to run

With Python 3.10 or later:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then run the notebooks in order. Notebook 01 creates `data/processed/boats_clean.csv`, which notebooks 02 and 03 use.

## Limitations

- Views cover only the last 7 days, so they are a snapshot, not a trend.
- The data has no information about the ads themselves, such as photos, description or time online, which are likely to matter.
- Price and size are strongly related, so their effects on views cannot be separated with this data.
- The results show associations, not causes.

## Next steps

- Model views with several characteristics at once (price, size, year, country and condition) to separate their effects.
- Add information about the ads, such as the number of photos, the length of the description and the time online.
- Collect views over a longer period.

## Author

Eduardo Sánchez-Durán · [LinkedIn](https://www.linkedin.com/in/eduardo-sanchez-data) · [GitHub](https://github.com/edsanzd)