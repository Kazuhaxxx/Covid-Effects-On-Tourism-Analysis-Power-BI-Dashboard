# Data Dictionary & Semantic Model Reference

This document details the source Excel workbook ([`Data/data.xlsx`](../Data/data.xlsx)) and the semantic model tables and measures referenced in [`Dashboard/Covid Tourism Dashboard.pbix`](../Dashboard/Covid%20Tourism%20Dashboard.pbix).

## Source Workbook Sheets (`Data/data.xlsx`)

### 1. `Tourist Arrival YearMonth`
Monthly aggregate international tourist arrivals in Malaysia (`60` data rows, `2019–2023`).

| Column | Type | Description |
| --- | --- | --- |
| `YEAR` | Integer | Calendar year (`2019` to `2023`) |
| `MONTH` | Text | Full month name (`JANUARY` to `DECEMBER`, note `JUN` for June) |
| `TOTAL` | Number | Total tourist arrivals for the year-month |

### 2. `Tourist Arrival YearCountry`
Annual tourist arrivals by country of origin (`230` data rows, `2019–2023`, `46` countries).

| Column | Type | Description |
| --- | --- | --- |
| `COUNTRY` | Text | Country or territory of origin (e.g., `SINGAPORE`, `INDONESIA`, `THAILAND`) |
| `YEAR` | Integer | Calendar year (`2019` to `2023`) |
| `TOTAL` | Number | Annual tourist arrivals from the country |

### 3. `Tourist Arrival MonthCountry`
Monthly tourist arrivals by country of origin (`3,240` data rows, `2014–2023`, `27` countries).

| Column | Type | Description |
| --- | --- | --- |
| `COUNTRY` | Text | Country or territory of origin |
| `YEAR` | Integer | Calendar year (`2014` to `2023`) |
| `MONTH` | Text | Month name |
| `TOTAL` | Number | Monthly tourist arrivals from the country |

### 4. `Expenditure Component`
Annual tourist expenditure broken down by spending category (`60` data rows, `2019–2023`, `12` components).

| Column | Type | Description |
| --- | --- | --- |
| `EXPENDITURE COMPONENT` | Text | Spending category (`Accommodation`, `Domestic Airfare`, `Entertainment`, `F&B`, `Fuel`, `International Airlines (Local)`, `Local Transport`, `Medical`, `Organized Tour`, `Others`, `Shopping`, `Sports`) |
| `YEAR` | Integer | Calendar year (`2019` to `2023`) |
| `RM (MIL)` | Number | Total expenditure in Malaysian Ringgit (millions) |

### 5. `ModeOfTransport&PointEntry`
Annual tourist arrivals by mode of transport, entry checkpoint, and Malaysian state (`175` data rows, `2019–2023`, `33` points of entry across `12` state groupings).

| Column | Type | Description |
| --- | --- | --- |
| `POINT OF ENTRY` | Text | Border checkpoint, airport, or port (e.g., `KLIA`, `KLIA 2`, `TAMBAK JOHOR (BSI)`, `BAYAN LEPAS INTERNATIONAL AIRPORT`) |
| `TYPE` | Text | Transport mode (`AIR`, `LAND`, `RAIL`, `SEA`) |
| `YEAR` | Integer | Calendar year (`2019` to `2023`) |
| `TOURIST ARRIVAL` | Number | Tourist arrivals recorded at that point of entry |
| `STATE` | Text | Malaysian state/federal territory (`JOHOR`, `KEDAH`, `KELANTAN`, `LABUAN`, `MELAKA`, `OTHERS`, `PERAK`, `PERLIS`, `PULAU PINANG`, `SABAH`, `SARAWAK`, `SELANGOR`) |

### 6. `Hotel Guest`
Annual hotel guests across Malaysia segmented by domestic and foreign guests (`160` data rows, `2019–2023`, `16` states/territories).

| Column | Type | Description |
| --- | --- | --- |
| `STATE` | Text | Malaysian state or federal territory (`16` regions including `KUALA LUMPUR`, `PUTRAJAYA`, `SELANGOR`, `JOHOR`, `SABAH`, `SARAWAK`, etc.) |
| `TYPE` | Text | Guest category (`DOMESTIC` or `FOREIGNER`) |
| `YEAR` | Integer | Calendar year (`2019` to `2023`) |
| `TOTAL GUEST` | Number | Total hotel guests |

---

## Calculated Model Table & Key DAX Measures

In addition to the six Excel source tables, the Power BI semantic model includes a calculated table and custom DAX measures used across the report pages:

| Table | Fields / Measures Used in Visuals | Purpose |
| --- | --- | --- |
| `Recovery Categories` | `Category`, `Pre Covid (%)`, `Post Covid (%)` | Powers the **Tourism Recovery by Sector** radar chart on the `HOME` page |
| `Tourist Arrival YearMonth` | `YearMonthDate`, `Total Tourist Difference (Current Year To 2021)`, `MaxArrivalMonth`, `MaxArrivalYear` | Supports timeline drill-down, YoY comparison to the 2021 trough, and peak-period KPI cards |
| `Tourist Arrival MonthCountry` | `Top 10 Tourist Arrivals` | Filters/ranks the top 10 contributing source countries |
| `Expenditure Component` | `Year Category`, `MaxExpenditureCategory` | Categorizes pre/post-COVID periods and identifies top spending category |
| `Hotel Guest` | `Year Category`, `Total Guests Combined`, `Total Domestic Guests`, `Total Foreigner Guests`, `MostVisitedState` | Tracks domestic vs. foreign recovery and leading hotel destination states |
| `ModeOfTransport&PointEntry` | `Most_Used_Entry_Type`, `Most_Used_Point_of_Entry_Name`, `KLIA`, `BSI`, `KLIA 1 AND 2 DIFFERENCE (%)`, `KLIA OVER BSI DIFFERENCE (%)`, `Pre-COVID Transport Arrivals`, `Post-COVID Transport Arrivals`, `Transport Recovery Rate` | Compares major air vs. land gateways (`KLIA` vs. `BSI`) and transport recovery rates |
