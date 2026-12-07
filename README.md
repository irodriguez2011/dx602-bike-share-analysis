# Bike Share Demand Analysis

Exploratory data analysis of hourly bike share rentals in Washington, D.C. (2011 to 2012), looking at how season, time of day, type of day, and weather shape demand, with a linear regression model built in scikit-learn.

Final project for DX602 (Python Programming), Boston University.

## About the project

The dataset contains 10,886 hourly records from Capital Bikeshare. Each row is one hour and includes the date and time, season, holiday and working day flags, weather conditions (temperature, feels-like temperature, humidity, wind speed), and the number of rentals by casual riders and registered members.

Questions investigated:
- How do rentals vary across seasons, months, and days of the week?
- Do casual riders and registered members behave differently?
- How strongly is temperature related to rental demand?
- Can a simple linear regression explain rental demand using weather features?

## Key findings

- Demand comes from two different groups of riders. Registered members make up 81% of rentals and ride mainly to commute, creating sharp peaks at 8am and 5pm on working days. Casual riders ride for leisure and are most concentrated on weekend and holiday afternoons.
- Summer is the busiest season, averaging about 234 rentals per hour, while winter averages about 116.
- Ridership grew by about 65% from 2011 to 2012.
- Temperature is the weather variable most closely linked to rentals (r = 0.39 hourly, 0.68 monthly), and it affects casual riders more than registered members.
- A linear regression using temperature, humidity, and year explains about 29% of the variation in hourly rentals. The biggest missing factor is the hour of day.

![Average rentals by hour of day](images/rentals_by_hour.png)

![Casual rider share by season and type of day](images/casual_share_by_season.png)

## Data cleaning highlights

- The season codes in the metadata were shifted by one season (code 1 covers January to March), so seasons were relabeled based on the actual months.
- Humidity readings of 0% on a single day were identified as sensor errors and set to missing.
- Zero wind speed readings were flagged as unreliable, since the instrument does not appear to record very light wind.

## Repository structure

| File | Description |
|---|---|
| `bike_share_analysis.ipynb` | The full analysis notebook |
| `data/bikes_final.csv` | Hourly rental dataset |
| `data/bike_metadata.xlsx` | Column descriptions |
| `images/` | Charts used in this README |
| `requirements.txt` | Python packages needed to run the notebook |

## How to run

Requires Python 3.10 or later.

1. Clone the repository:
   ```bash
   git clone https://github.com/irodriguez2011/dx602-bike-share-analysis.git
   cd dx602-bike-share-analysis
   ```

2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook:
   ```bash
   jupyter notebook bike_share_analysis.ipynb
   ```

Then run all cells from top to bottom.

## Tools

Python, pandas, matplotlib, scikit-learn, Jupyter Notebook

## Author

Isamar Rodriguez
