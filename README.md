# Canadian Fuel Consumption Analysis

## Project Overview

This project investigates the factors associated with vehicle fuel
consumption in Canada using statistical regression methods and
2025 fuel consumption ratings published by Natural Resources Canada.

The analysis is conducted as part of the DSCI 6619 / STAT 6519
Regression Models course at Memorial University of Newfoundland.

## Objectives

- Explore the distribution of vehicle fuel consumption.
- Investigate relationships between vehicle characteristics and fuel consumption.
- Develop and evaluate statistical regression models.
- Assess model assumptions and adequacy.
- Interpret the statistical and practical significance of the findings.

## Data Source

- Provider: Natural Resources Canada (NRCan)
- Dataset: 2025 Fuel Consumption Ratings
- Licence: Open Government Licence - Canada

## Technologies

- R
- R Markdown
- Tidyverse
- Pandoc
- TinyTeX
- Git and GitHub

## Project Structure

- `data/`: Original dataset
- `report.Rmd`: Reproducible statistical analysis and report
- `report.pdf`: Generated PDF report

## Reproducibility

To generate the PDF report, execute the following command
from the project root directory:

```bash
Rscript -e "rmarkdown::render('report.Rmd')"
```

## Author

Mohammed Laalahmi

Master of Data Science

Memorial University of Newfoundland

## Project Status

In development.
