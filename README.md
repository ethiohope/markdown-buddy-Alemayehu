# AI Assistance Declaration

> **Declaration:** In accordance with course guidelines, AI (Gemini / ChatGPT) was used solely as a design assistant for structure, Markdown layout, and text drafting. All R calculations, data verification checks (via Google Sheets), and manual reviews were performed directly by the author. No real or personal private data was uploaded.

---

# Retail Sales Analytics & Forecasting (`retail-sales-r`)

![R Version](https://img.shields.io/badge/R-%E2%89%A5%204.2.0-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Build](https://img.shields.io/badge/Status-Verified-brightgreen.svg)

## Overview
This repository provides an end-to-end data processing and visualization pipeline for synthetic retail sales data. The project calculates quarterly revenue metrics, models regional store performance, and generates automated visualizations to support data-driven business inventory decisions.

## Features
- **Data Preprocessing**: Cleans and validates daily transaction logs.
- **Exploratory Data Analysis (EDA)**: Summarizes sales revenue by region and product category.
- **Visualization**: Generates publication-ready plots using `ggplot2`.

## Repository Structure
```text
markdown-buddy-Alemayehu/
│
├── data/
│   └── synthetic_retail_sales.csv   # Input dataset (synthetic)
├── R/
│   └── sales_analysis.R             # Core analytics script
├── docs/
│   └── sales_analysis_docs.Rmd      # R Markdown script documentation
├── README.md                        # Repository overview & setup guide
# Install required CRAN packages
install.packages(c("tidyverse", "knitr", "rmarkdown", "lubridate"))
├── Reflection.md                    # Assignment reflection & AI ethics
└── LICENSE                          # MIT License
git clone [https://github.com/your-username/markdown-buddy-](https://github.com/your-username/markdown-buddy-)[yourname].git
source("R/sales_analysis.R")
library(tidyverse)

# Load synthetic transaction data
sales_data <- read_csv("data/synthetic_retail_sales.csv")

# Compute regional revenue metrics
regional_summary <- sales_data %>%
  group_by(region) %>%
  summarise(
    total_revenue = sum(sales_amount, na.rm = TRUE),
    avg_order_val  = mean(sales_amount, na.rm = TRUE)
  )

print(regional_summary)

---

### File 2: `docs/sales_analysis_docs.Rmd`
*Place this inside a `docs` folder or at the root of your repository.*

````markdown
---
title: "Script Documentation: Retail Sales Analysis (`sales_analysis.R`)"
author: "Data Science Team"
date: "`r Sys.Date()`"
output: 
  html_document:
    toc: true
    toc_float: true
    theme: flatly
---

> **AI Assistance Declaration**  
> In accordance with course guidelines, AI was used solely for formatting suggestions and Markdown layout structuring. All R code logic and data computations were independently generated and verified.

---

# Purpose

The `sales_analysis.R` script ingests raw synthetic transaction records, cleans missing values, aggregates sales by region and category, and outputs summary statistics alongside visual summaries.

---

# Inputs & Dependencies

## Required R Packages
- `tidyverse` (`readr`, `dplyr`, `ggplot2`)
- `lubridate`

## Input Data Specs
The script expects a CSV file (`data/synthetic_retail_sales.csv`) with the following fields:

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `transaction_id` | Integer | Unique identifier for transaction |
| `date` | Date (`YYYY-MM-DD`) | Date of sale |
| `region` | Character | Store location region (North, South, East, West) |
| `sales_amount` | Numeric | Total monetary transaction value ($) |

---

# Core Analysis Pipeline

## 1. Data Ingestion & Data Validation
```r
library(tidyverse)
library(lubridate)

# Load synthetic data
df <- read_csv("../data/synthetic_retail_sales.csv")

# Data health check
glimpse(df)
stopifnot(all(c("transaction_id", "date", "region", "sales_amount") %in% names(df)))
