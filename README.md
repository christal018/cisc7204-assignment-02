# CISC7204 Assignment 02 - Module 05 Final Project - Part 02

## Automobile Sales Statistics Dashboard

**Student ID:** MC660725
**Name:** GAO SIHAN

This repository showcases my own part (Lab 02) of the CISC7204 Assignment 02
Module 05 final pair project. The partner's Lab 01 notebook is not published here.

This project contains the completed dashboard of the Module 05 final project.
It is built from the provided skeleton file
`DV0101EN-Final-Assign-Part-2-Questions.py` with every REVIEW/TASK placeholder
completed.

## Files

| File | Description |
|------|-------------|
| `automobile_sales_dashboard.py` | "Automobile Sales Statistics Dashboard". An interactive dashboard with two report types: Yearly Statistics and Recession Period Statistics. |
| `screenshots/` | Screenshots of the running dashboard (both reports). |

## How to run

The script loads the automobile sales dataset, starts the Dash development
server and prints the local address (e.g. `http://127.0.0.1:8055`). Open that
address in a browser.

```bash
pip install -r requirements.txt
python automobile_sales_dashboard.py
# then open http://127.0.0.1:8055
```

## What the dashboard does

- Two dropdowns:
  - `select-statistics` — choose the report type
    (Yearly Statistics / Recession Period Statistics).
  - `select-year` — choose the year (disabled when the recession report is
    selected).
- Recession Period Statistics report:
  - line chart: average automobile sales fluctuation over the recession period;
  - bar chart: average number of vehicles sold by vehicle type;
  - pie chart: total expenditure share by vehicle type during recessions;
  - bar chart: effect of unemployment rate on vehicle type and sales.
- Yearly Statistics report (for the selected year):
  - line chart: yearly automobile sales;
  - line chart: total monthly automobile sales;
  - bar chart: average vehicles sold by vehicle type;
  - pie chart: total advertisement expenditure for each vehicle.
- Two callbacks: one enables/disables the year dropdown, the other
  (`update_output_container()`) computes and returns the report figures.

## Dataset

`automobile-sales.csv`, read directly from the URL provided in the lab.
