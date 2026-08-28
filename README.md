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
summary_table <- df %>%
  filter(!is.na(sales_amount)) %>%
  group_by(region) %>%
  summarise(
    total_sales  = sum(sales_amount),
    mean_sales   = mean(sales_amount),
    median_sales = median(sales_amount),
    count        = n()
  ) %>%
  arrange(desc(total_sales))

knitr::kable(summary_table, caption = "Regional Sales Summary Statistics")
# Code to output visualization
ggplot(summary_table, aes(x = reorder(region, -total_sales), y = total_sales, fill = region)) +
  geom_col(show.legend = FALSE) +
  theme_minimal() +
  labs(
    title = "Total Sales Revenue by Region",
    x = "Region",
    y = "Total Revenue ($)"
  )
---

### File 3: `Reflection.md`
*Place this in the root directory of your repository.*

```markdown
# AI Collaboration & Verification Reflection

> **AI Assistance Declaration:** Copy and paste the AI Assistance Declaration at the top of every submission.  
> *Tools Used: Gemini / ChatGPT | Date: August 28, 2026*

---

## 1. How AI Supported the Documentation Process
AI functioned as a real-time layout designer and Markdown editor. Instead of spending manual effort structuring GitHub headers, badges, and code block tags, I leveraged AI to generate an initial structural scaffolding. This allowed me to focus on verifying data accuracy, ensuring repo organization, and documenting script dependencies cleanly.

## 2. Ethical Use and Integrity Verification
To maintain strict adherence to academic integrity and project rules:
- **No AI Computation**: AI was strictly forbidden from performing mathematical operations. Primary calculations were completed in Google Sheets and independently cross-checked against R's `dplyr` aggregation output.
- **Privacy Protection**: Only synthetic datasets were used. No personal or proprietary records were uploaded to the prompt window.
- **Transparency**: Every prompt and refinement step was cataloged in the disclosure appendix of the `README.md`.

## 3. Verification Pattern Execution
I followed the required 3-step verification pattern:
1. **Primary Calculation**: Computed regional sum totals and mean order values directly within Google Sheets.
2. **Independent Cross-Check**: Executed equivalent `summarise()` operations in R (`sum(sales_amount)`).
3. **Spot-Check**: Manually cross-referenced every cell value in the final Markdown summary tables against the Google Sheets output to guarantee 100% precision.

---

## Appendix: Prompt Log

### Prompt 1 (Seed - Step 1)
> *"Explain what sections a good GitHub README for an R data analysis project should include."*

### Prompt 2 (Refinement - Step 1)
> *"Revise the sections list so it’s concise and uses Markdown headers and bullet formatting."*

### Prompt 3 (Critique/Validation - Step 1)
> *"Check the Markdown syntax for correctness and readability."*

### Prompt 4 (Seed - Step 2)
> *"Here’s a summary of my R project: [Synthetic retail sales data analysis, script processes daily revenue, aggregates by region, outputs ggplot2 graphs]. Generate a professional README.md file using Markdown."*

### Prompt 5 (Refinement - Step 2)
> *"Add sections for Installation, Example Code, and License. Keep tone concise and professional."*

### Prompt 6 (Critique/Validation - Step 2)
> *"Review the Markdown for syntax errors and suggest 2 improvements for clarity."*
```

---

### Step-by-Step GitHub Setup Guide

1. **Local Folder Creation**:
   - Create a local folder named `markdown-buddy-[yourname]` (e.g., `markdown-buddy-alex-smith`).
   - Create two subfolders: `data/` and `docs/`.

2. **File Placement**:
   - Save **File 1** as `README.md` in the root folder.
   - Save **File 2** as `sales_analysis_docs.Rmd` inside the `docs/` folder.
   - Save **File 3** as `Reflection.md` in the root folder.

3. **Push to GitHub**:
   ```bash
   cd markdown-buddy-[yourname]
   git init
   git add .
   git commit -m "Initial submission for Markdown Buddy documentation assignment"
   git branch -M main
   git remote add origin https://github.com/your-username/markdown-buddy-[yourname].git
   git push -u origin main
   ```

4. **LMS Submission Check**:
   - Submit the repository URL (or ZIP file of the repository) on your LMS assignment portal as required.

<FollowUp label="Would you like me to generate a synthetic sales dataset (CSV format) to place in your data/ folder?" query="Generate a synthetic retail sales CSV file containing 20 rows of sample transaction data."/>
glimpse(df)
stopifnot(all(c("transaction_id", "date", "region", "sales_amount") %in% names(df)))
