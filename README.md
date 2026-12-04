# STAT796-Project
# [hotel-booking-cancellation]([https://github.com/Jclauson06/STAT796-Project/edit/main/README.md])

# Predicting Hotel Booking Cancellations: A Logistic Regression Analysis

**Jake Clauson**  
STAT 796 – Categorical Data Analysis  
December 4, 2026

## Executive Summary

Hotel booking cancellations create uncertainty for revenue, room availability, and operational planning. Using 119,390 reservations from two Portuguese hotels, this project developed logistic regression models to predict booking cancellations and identified lead time, hotel type, and deposit type as important factors associated with cancellation. On held-out data, the regular logistic regression model achieved 81.2% accuracy and an AUC of 0.856, while a downsampled model improved cancellation sensitivity from 60.9% to 72.9% but generated more false alarms. Under illustrative decision costs of $150 per missed cancellation and $200 per false alarm, the regular model had a lower estimated total cost ($719,050 versus $893,550), suggesting that it may provide a more practical balance between identifying cancellations and avoiding unnecessary operational responses.

## Full Report

[View the Full Statistical Report](https://jclauson06.github.io/STAT796-Project/analysis.html)

If GitHub displays the HTML source instead of the rendered report, download the HTML file and open it in a web browser.

## Reproduce the Analysis

1. Download or clone this repository.
2. Open `analysis.Rmd` in RStudio.
3. Install the required R packages if needed:

   ```r
   install.packages(c(
     "tidyverse",
     "readr",
     "ggplot2",
     "patchwork",
     "tidymodels",
     "themis",
     "broom",
     "rmarkdown",
     "knitr"
   ))
   ```

4. Run the R Markdown file and select **Knit to HTML**. The analysis uses the publicly available Hotel Booking Demand dataset.

## Data Source

Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief, 22*, 41–49. https://doi.org/10.1016/j.dib.2018.11.126

[Public Dataset (TidyTuesday)](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-02-11)

