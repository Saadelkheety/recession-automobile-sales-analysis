# Impact of Recessions on Automobile Sales

Final project for IBM's Data Visualization course. It analyses historical sales for XYZAutomotives, a fictional car company, and shows its directors how recessions affected sales.

> The dataset is synthetic and was created for this assignment. The findings do not describe a real market.

**Status:** project set up. The dataset, analysis and dashboard have not been added yet.

```mermaid
flowchart LR
    D[(Sales dataset)] --> P1["Part 1: static charts<br/>pandas, Matplotlib, Seaborn, Folium"]
    D --> P2["Part 2: dashboard<br/>Plotly, Dash"]
    P1 --> I[Insights for the directors]
    P2 --> I
```

## Part 1: Visualizations

| Task | Question | Chart | Done |
|---|---|---|:-:|
| 1.1 | How do sales change from year to year? | Line (pandas) | ☐ |
| 1.2 | How does advertising spend relate to sales outside recessions? | To be chosen | ☐ |
| 1.3 | How do sales by vehicle type differ between recession and non-recession periods? | Seaborn comparison | ☐ |
| 1.4 | How does GDP vary in recession and non-recession periods? | Line subplots | ☐ |
| 1.5 | How does seasonality affect sales? | Bubble | ☐ |
| 1.6 | Does average vehicle price correlate with sales volume during recessions? | Scatter (Matplotlib) | ☐ |
| 1.7 | How is advertising spend split between recession and non-recession periods? | Pie | ☐ |
| 1.8 | How is recession advertising spend split across vehicle types? | Pie | ☐ |
| 1.9 | How does unemployment affect sales by vehicle type during recessions? | Line | ☐ |

## Part 2: Dashboard

| Task | Deliverable | Done |
|---|---|:-:|
| 2.1 | Dash application with a meaningful title | ☐ |
| 2.2 | Drop-down menus with appropriate titles and options | ☐ |
| 2.3 | Output division with an id and class name | ☐ |
| 2.4 | Callbacks that update the input and output containers | ☐ |
| 2.5 | Recession Report Statistics graphs | ☐ |
| 2.6 | Yearly Report Statistics graphs | ☐ |

## Recession periods

| # | Period |
|:-:|---|
| 1 | 1980 |
| 2 | 1981 to 1982 |
| 3 | 1991 |
| 4 | 2000 to 2001 |
| 5 | End of 2007 to mid 2009 |
| 6 | February to April 2020 (Covid-19) |

## Data dictionary

| Column | Meaning |
|---|---|
| `Date` | Month-end date of the observation |
| `Recession` | 1 = recession, 0 = normal |
| `Automobile_Sales` | Vehicles sold in the period |
| `GDP` | GDP per capita, in USD |
| `Unemployment_Rate` | Monthly unemployment rate |
| `Consumer_Confidence` | Synthetic consumer confidence index |
| `Seasonality_Weight` | Seasonal effect on sales: above 1 is stronger than average, below 1 is weaker, around 1 is neutral |
| `Price` | Average vehicle price in the period |
| `Advertising_Expenditure` | Company advertising spend |
| `Vehicle_Type` | SuperMiniCar, SmallFamilyCar, MediumFamilyCar, ExecutiveCar or Sports |
| `Competition` | Market competition, such as number of competitors or major manufacturers' market share |
| `Month` | Month taken from `Date` |
| `Year` | Year taken from `Date` |
