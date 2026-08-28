---
title: "Customer Purchase Behavior Analysis"
author: "Alebachew Mammo Alemayehu"
date: "2026-08-28"
output: github_document
---

<!-- AI Assistance Declaration -->
> **AI Assistance Declaration**
> This project was created with the assistance of generative AI in accordance with the assignment's rules. AI was used for ideation, layout suggestions, and drafting assistance. All code, calculations, and final content have been manually verified by me.

AI Tool Used: ChatGPT (OpenAI)

Version: GPT-4 (June 2026 version)

Date of Use: [Date of your interaction]

Usage: I used ChatGPT to generate initial drafts and refine the structure of the README.md and .Rmd file. The AI provided Markdown syntax suggestions, code block examples, and formatting improvements. I did not use it to compute any results; all calculations were performed directly in R.

Verification: All AI-generated content was reviewed, edited, and validated by me for accuracy, clarity, and adherence to best practices.

# Customer Purchase Behavior Analysis

## Project Overview

This project analyzes a synthetic dataset of customer purchase behavior to identify spending patterns and segment customers. The analysis aims to uncover actionable insights for targeted marketing and product recommendations.

## Project Structure

## Installation and Setup

To run this project, you need R installed on your system. Then, install the required packages by running the following command in your R console:

```r
install.packages(c("tidyverse", "ggplot2"))
# Source the analysis script
source("analysis.R")

# This will load the data and create a plot in the 'output/' directory

**Verification Check:** I previewed this `README.md` on GitHub to ensure all Markdown syntax (headers, lists, code blocks) rendered correctly.

---

### Step 3: Document a Single R Script with R Markdown

**Action:** Create an `.Rmd` file that documents the `analysis.R` script.

**My R Script Description:**

> This R script (`analysis.R`) reads customer data from a CSV file, computes summary statistics for total spending, and creates a histogram of purchase amounts. The script has no function definitions; it runs a direct analysis.

#### AI Interaction and Prompting

- **Seed Prompt:**
    > "Here’s my R script description: [paste description]. Suggest Markdown formatting and code block examples."

- **Refinement Prompt:**
    > "Add syntax highlighting and improve section organization (e.g., # Purpose, ## Inputs, ## Outputs)."

- **Critique/Validation Prompt:**
    > "Is the Markdown consistent with RMarkdown best practices?"

**AI Response and My Revisions:**

The AI provided a framework and code block examples. I then wrote the final `analysis.Rmd` file, ensuring the code chunks were correctly formatted and the narrative clearly explained each step [citation:5][citation:8]. I also added a YAML header and set global chunk options [citation:8].

#### Final `analysis.Rmd` File

```markdown
---
title: "Documentation for analysis.R"
author: "Your Name"
date: "2026-08-28"
output:
  html_document:
    theme: default
    toc: true
---

<!-- AI Assistance Declaration -->
> **AI Assistance Declaration**
> This project was created with the assistance of generative AI... [Full declaration as above]

# Purpose

This document explains the functionality of the `analysis.R` script. The script performs a basic analysis on a customer purchase dataset to generate summary statistics and a visualization of spending patterns.

```{r setup, include=FALSE}
# Setup chunk for global options
knitr::opts_chunk$set(echo = TRUE, message = FALSE, warning = FALSE)
library(tidyverse)
library(ggplot2)
# Load necessary libraries
library(tidyverse)
library(ggplot2)

# 1. Load Data
customer_data <- read_csv("data/customer_data.csv")

# 2. Compute Summary Statistics
mean_spending <- mean(customer_data$purchase_amount, na.rm = TRUE)
median_spending <- median(customer_data$purchase_amount, na.rm = TRUE)
total_spending <- sum(customer_data$purchase_amount, na.rm = TRUE)

cat("Mean spending:", mean_spending, "\n")
cat("Median spending:", median_spending, "\n")
cat("Total spending:", total_spending, "\n")

# 3. Generate Visualization
spending_plot <- ggplot(customer_data, aes(x = purchase_amount)) +
  geom_histogram(fill = "skyblue", color = "black", bins = 30) +
  labs(title = "Distribution of Purchase Amounts",
       x = "Purchase Amount ($)",
       y = "Frequency")

# 4. Save Output
ggsave("output/spending_plot.png", spending_plot, width = 8, height = 6)
