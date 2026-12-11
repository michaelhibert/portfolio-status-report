# Portfolio Status Report

A Python and pandas notebook that turns a project portfolio spreadsheet into a status report, the way a PMO would review budget health.

**[View the notebook](Portfolio_Status_Report.ipynb)** · [Open in Colab](https://colab.research.google.com/github/michaelhibert/portfolio-status-report/blob/main/Portfolio_Status_Report.ipynb)

## What it does

- Reads a 20-project portfolio from a CSV file
- Calculates budget variance in dollars and percent for each project
- Assigns Red / Yellow / Green status (over 10% = Red, over 5% = Yellow)
- Summarizes portfolio totals and status counts
- Lists at-risk projects, worst first
- Rolls up budget and variance by category
- Draws a color-coded chart of variance by project

## Built with

Python, pandas, matplotlib, Google Colab

## About the data

Project names and budget figures are illustrative sample data, not real financials.

## Author

Michael Hibert, PMP, PMI-CPMAI
