# housing-board
13,549 rows and 6 columns (date, area, average_price, code, houses_sold, no_of_crimes). It covers monthly records from Jan 1995 to Jan 2020 for 45 areas: London boroughs, inner/outer London, and English regions, plus England overall. Missing values: houses_sold has 94 and no_of_crimes has 6,110.


# Housing Data Analysis

Exploratory data analysis (EDA) of UK housing prices, sales and crime data using Python.

## Dataset
`5. Housing Data.csv` contains monthly records from **January 1995 to January 2020**
for **45 areas** (London boroughs, inner/outer London, English regions and England overall).

| Column | Description |
|---|---|
| `date` | Month of the record |
| `area` | Borough or region name |
| `average_price` | Average house price |
| `code` | Area code |
| `houses_sold` | Number of houses sold |
| `no_of_crimes` | Number of crimes recorded |

- Rows: 13,549 | Columns: 6
- Missing values: `houses_sold` (94) and `no_of_crimes` (6,110)

## What the notebook does
- Loads the data and checks for missing values (with a seaborn heatmap)
- Converts `date` to datetime and extracts year and month
- Filters records with zero crimes
- Plots the yearly **maximum, minimum and mean average price** for England
- Fills missing crime counts with 0 and finds the area with the highest crimes
- Identifies areas where the average price is below £100,000

## Tech stack
Python, Pandas, Seaborn, Matplotlib, Jupyter Notebook

## How to run
1. Clone the repo
2. Install dependencies: `pip install pandas seaborn matplotlib jupyter`
3. Make sure the CSV file name matches the one used in the notebook
4. Open `housing_Data.ipynb` and run all cells

## Files
- `housing_Data.ipynb` – analysis notebook
- `5. Housing Data.csv` – dataset
