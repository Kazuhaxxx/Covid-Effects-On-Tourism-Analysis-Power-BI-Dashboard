# COVID-19 Effects on Tourism Analysis — Power BI Dashboard

An interactive multi-page Power BI report (**Tourism Insights Dashboard**) analyzing the impact of the COVID-19 pandemic and subsequent post-pandemic recovery on Malaysia's tourism industry across **2019–2023** (with historical country-month arrival records extending back to **2014**).

---

## Project Overview

The dashboard evaluates how border closures, movement restrictions, and reopening phases affected Malaysia's tourism ecosystem across four core pillars:

1. **Tourist Arrivals** — Monthly, annual, and country-level arrival volume shifts from pre-pandemic (`2019`) through the pandemic trough (`2020–2021`) and rebound (`2022–2023`).
2. **Tourist Expenditure** — Spending across `12` expenditure components (RM Millions), highlighting shifts in Accommodation, F&B, Shopping, and Airfare.
3. **Hotel Accommodation** — Domestic vs. foreign hotel guest resilience across `16` Malaysian states and federal territories.
4. **Transport & Points of Entry** — Arrival distribution across `AIR`, `LAND`, `RAIL`, and `SEA` channels and `33` entry checkpoints (including `KLIA`, `KLIA 2`, and `Tambak Johor (BSI)`).

---

## Dashboard Overview

<img width="1545" height="855" alt="image" src="https://github.com/user-attachments/assets/c19bce4b-fe9f-4b31-9293-1643b20a8180" />
<img width="1532" height="857" alt="image" src="https://github.com/user-attachments/assets/fb505dbc-788e-481c-a69d-0a829ebfcd3a" />
<img width="1542" height="852" alt="image" src="https://github.com/user-attachments/assets/5e750a44-af99-4213-8d24-e7447e309011" />
<img width="1535" height="856" alt="image" src="https://github.com/user-attachments/assets/f0b5562b-2572-4a06-baac-295becd56ef9" />
<img width="1536" height="848" alt="image" src="https://github.com/user-attachments/assets/c6f31c36-e013-4ee9-88ed-d3d37602e0ee" />


## Key Dataset Highlights (`2019–2023`)

| Year | Tourist Arrivals | Tourist Expenditure (RM Mil) | Total Hotel Guests | Phase |
| --- | ---: | ---: | ---: | --- |
| **2019** | 26,100,784 | 86,143.4 | 79,929,206 | Pre-COVID Baseline |
| **2020** | 4,332,722 | 12,688.7 | 35,405,021 | Pandemic Onset |
| **2021** | 134,728 | 238.7 | 20,060,819 | Pandemic Trough |
| **2022** | 10,070,964 | 27,861.3 | 73,947,778 | Border Reopening |
| **2023** | 20,141,846 | 71,308.5 | 93,258,797 | Post-COVID Recovery |

- **International arrivals** fell by **99.5%** from `26.10M` (`2019`) to `134.7K` (`2021`), before recovering to `20.14M` (`77.2%` of the 2019 level) in `2023`.
- **Tourism expenditure** dropped from `RM 86,143.4M` (`2019`) to `RM 238.7M` (`2021`), rebounding to `RM 71,308.5M` (`82.8%` of 2019) in `2023`.
- **Hotel occupancy demand** showed strong domestic resilience and surged to `93.26M` total guests in `2023`, surpassing the `2019` baseline (`116.7%`).

---

## Dashboard Pages

The Power BI report ([`Dashboard/Covid Tourism Dashboard.pbix`](Dashboard/Covid%20Tourism%20Dashboard.pbix)) is organized into **5 interactive pages** with unified navigation and year slicing:

### 1. `HOME` — Executive Overview
- **KPI Cards:** Tourist Arrival, Total Expenditure, Total Hotel Guest, Most Used Entry Type
- **Visuals:**
  - *Tourism Recovery by Sector* (Radar Chart comparing Pre-COVID % vs. Post-COVID %)
  - *Total Tourist Arrival (Month)* (Line Chart)
  - *Tourist Arrival (Type)* (Donut Chart by transport mode)
  - *Total of Hotel Guest (State)* (Area Chart split by Domestic vs. Foreigner)

### 2. `TOURIST ARRIVAL ANALYSIS`
- **KPI Cards:** Total Tourist Arrival, Peak Arrival Month (`MaxArrivalMonth`), Peak Arrival Year (`MaxArrivalYear`), Most Used Entry Type
- **Visuals:**
  - *Timeline of Tourist Arrival* (Area Chart with Year / Quarter / Month / Day drill-down)
  - *Tourist Arrival (Year)* (Clustered Column Chart with tooltip showing variance vs. `2021`)
  - *Total Tourist Arrival (Month)* (Line Chart)
  - *Top 10 Most Contribute Country* (Treemap of top source markets)

### 3. `EXPENDITURE ANALYSIS`
- **KPI Cards:** Total Expenditure (RM Mil), Top Expenditure Category (`MaxExpenditureCategory`)
- **Visuals:**
  - *Expenditure Trend (2019 to 2023)* (Area Chart across Pre/Post-COVID year categories)
  - *Total Expenditure (Year)* (Column Chart by expenditure component)
  - *Total Expenditure Component for 2019 to 2023* (Clustered Column Chart comparing components year-over-year)

### 4. `ACCOMODATION ANALYSIS`
- **KPI Cards:** Total Guests Combined, Total Domestic Guests, Total Foreigner Guests, Most Visited State
- **Visuals:**
  - *Guest Type* (Donut Chart: Domestic vs. Foreigner)
  - *Hotel Guest Trend (2019 to 2023)* (Stacked Area Chart)
  - *Domestic vs. Foreign Guest by State (2019 to 2023)* (Clustered Column Chart across all 16 states/territories)

### 5. `TRANSPORT & ENTRY POINT`
- **KPI Cards:** Total Tourist Arrival, Most Used Point of Entry, Most Used Entry Type
- **Visuals:**
  - *Total of Tourist Arrival by POE* (Clustered Column Chart across checkpoints)
  - *Tourist Arrival KLIA vs. BSI* (Clustered Column Chart with `%` difference tooltips)
  - *Comparison Pre and Post COVID* (Clustered Column Chart with Transport Recovery Rate)
  - *Tourist Arrival (Type)* (Donut Chart) & *Top State Contributes as POE* (Treemap)
  - Interactive transport-type button slicer (`AIR`, `LAND`, `RAIL`, `SEA`)

---

## Repository Structure

```text
.
├── Dashboard/
│   └── Covid Tourism Dashboard.pbix   # Power BI Desktop report & semantic model
├── Data/
│   └── data.xlsx                      # Source workbook (6 worksheets)
├── docs/
│   └── data-dictionary.md             # Table schemas & DAX measure reference
├── .gitattributes                     # Binary & line-ending rules for Git
├── .gitignore                         # Ignore temp/lock/OS files
├── LICENSE                            # MIT License
└── README.md                          # Project documentation
```

For full column-level schemas and model measures, see [`docs/data-dictionary.md`](docs/data-dictionary.md).

---

## Tech Stack & Visuals

- **BI & Visualization:** Microsoft Power BI Desktop (`Innovate` theme)
- **Data Transformation & Modeling:** Power Query & DAX calculated measures/tables
- **Data Source:** Microsoft Excel (`Data/data.xlsx`)
- **Embedded Custom Visuals:** `Radar Chart (3.1.3.0)` (plus registered support for `Inforiver Analytics+`, `Power KPI`, `Dual Y-Axis Combo Chart`, `Table Heatmap`, `Heat map`, and `Google Trends`)

---

## How to Open & Use

1. **Prerequisites:** Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. **Clone the repository:**
   ```bash
   git clone https://github.com/Kazuhaxxx/Covid-Effects-On-Tourism-Analysis-Power-BI-Dashboard.git
   cd Covid-Effects-On-Tourism-Analysis-Power-BI-Dashboard
   ```
3. **Open the report:** Launch [`Dashboard/Covid Tourism Dashboard.pbix`](Dashboard/Covid%20Tourism%20Dashboard.pbix) in Power BI Desktop.
4. **Refresh data (optional):** If updating `Data/data.xlsx`, go to **Transform data -> Data source settings** in Power BI Desktop and point the Excel workbook path to your local `Data/data.xlsx` location, then click **Refresh**.

---

## License

This project is licensed under the [MIT License](LICENSE).
