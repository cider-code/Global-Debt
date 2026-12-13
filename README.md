# Global Debt (1950–2022): How Much Do Countries Really Owe?

A Power BI dashboard that tracks 70+ years of debt across 190 countries, comparing government, private, household and corporate debt as a share of GDP.

![Dashboard preview](https://github.com/cider-code/Global-Debt/blob/main/Global%20debt.png)

## Why I built this

Debt is usually reported as one big scary number. I wanted to break it apart: who owes the most, what kind of debt it is, and how it has changed since 1950. The brief asked for six insights and a dynamic dashboard, so I built around these questions:

- Which countries carry the heaviest average debt?
- How has global debt moved over time?
- Which type of debt makes up the biggest share?
- Where do the extreme spikes happen?
- How does household debt differ around the world?

## Key insights

1. **Debt has climbed dramatically since 1950.** The average debt-to-GDP ratio rose from the low single digits in 1950 to roughly 65–70% around 2020, with a dip in the last couple of years of the data.
2. **Japan sits at the top for average debt**, followed by Iceland, the Netherlands, Cyprus and Lebanon. Advanced economies make up much of the top 20, not just crisis countries.
3. **The extremes are far beyond the averages.** The highest single reading is **677.18% of GDP**. São Tomé and Príncipe, Iceland and Liberia lead the max-debt chart, so these are one-off spikes rather than typical levels.
4. **Private debt is the largest slice** of the five categories, with central government debt second and household debt the smallest.
5. **Household debt clusters in Europe, North America and a few advanced Asia-Pacific economies**, based on the bubble map.
6. **The average and the maximum tell different stories.** The average line climbs steadily, but the maximum line swings sharply, which shows how much a few countries distort the picture.

## Tech Stack

| Layer | Tool | What I used it for |
|---|---|---|
| Data source | 5 CSV files (IMF Global Debt Database) | Central government, general government, household, non-financial corporate and private debt |
| Data cleaning | Power Query (M) | Importing, typing, renaming and tagging each file, then appending and unpivoting |
| Data modeling | Power BI Desktop | Combined fact table linked to a year table |
| Calculations | DAX | Average, max and min debt, country count, and category-specific measures |
| Visualization | Power BI | Bar, line, donut and map visuals, KPI cards, and slicers for country, year and debt type |
| Version control | Git and GitHub | Hosting the project files and this README |

## How it's built

**Power Query**
- Imported five CSVs, one per debt category, each with one column per year (1950–2022)
- Promoted headers and set data types
- Renamed `country_name` to `country` and added a `Debt Category` column to each table
- Appended all five tables into one (`A Global Debt`)
- Unpivoted the year columns into `year` and `Debt value` so the data is tidy and easy to filter

**Data model**
- `A Global Debt` (fact table), linked to `YearTable` on year
- `YearTable = GENERATESERIES(1950, 2022, 1)`

**DAX measures**
```dax
Avg Debt % GDP = AVERAGE('A Global Debt'[Debt value])

Max Debt % GDP = MAX('A Global Debt'[Debt value])

Total Country = DISTINCTCOUNT('A Global Debt'[country])

Avg Private Debt =
CALCULATE(
    AVERAGE('A Global Debt'[Debt value]),
    'A Global Debt'[Debt Category] = "Private Debt"
)

Avg Household Debt =
CALCULATE(
    AVERAGE('A Global Debt'[Debt value]),
    'A Global Debt'[Debt Category] = "Household Debt"
)

Avg Gov. Debt % GDP =
CALCULATE(
    AVERAGE('A Global Debt'[Debt value]),
    'A Global Debt'[Debt Category] IN {
        "Central Government Debt",
        "General Government Debt"
    }
)
```

**Visuals:** country ranking bar chart, debt over time (1950–2022), five-category donut, household debt map, max-debt ranking, and avg vs max trend by category, with slicers for Debt Type, Country and Year.

## Data

The Global Debt Database is from the **International Monetary Fund (IMF)**. It covers an unbalanced panel of 190 advanced, emerging and low-income economies, with records back to 1950.

Reference: Mbaye, S., Moreno-Badia, M., and Chae, K. (2018). *Global Debt Database: Methodology and Sources.* IMF Working Paper.

Source: *add dataset link here*

## Limitations

- **The panel is unbalanced.** Not every country has data for every year, especially in the early decades, so early-year averages rest on fewer countries.
- **Categories overlap.** Under IMF definitions, private debt includes household and corporate debt, and general government debt includes central government debt. Pooled averages across all five categories should be read with that in mind, and comparing categories side by side is safer.
- **Averages hide extremes.** A handful of countries with very high spikes pull the maximum far above typical levels.

## Files

```
├── Global_Debt.pbix
├── data/
├── images/
│   └── dashboard.png
└── README.md
```

## About me

I'm Cider (Sokunbi Victor Oluwaseun), a data analyst working with Power BI, Excel, and Python. This is part of my #PowerBIPortfolioSeries.

If you have feedback or want to talk through the project, I'd love to hear from you on [LinkedIn](https://www.linkedin.com/in/victor-sokunbi-26217a22b/).
