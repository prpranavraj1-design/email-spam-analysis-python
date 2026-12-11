# Email Spam Classification — Exploratory Data Analysis (EDA)

Exploratory data analysis and data preprocessing workflow on an email spam classification dataset using Python (`pandas`, `numpy`, `matplotlib`, and `seaborn`).

## Overview

This project inspects and prepares an email dataset (`3,921` records across `22` initial features, including target `spam`, message metadata, formatting/character counts, and spam-related indicators) for downstream analysis or classification modeling.

## What This Notebook Covers

- **Data Exploration:** Dataset dimensions, column data types, summary statistics, null-value checks, and duplicate row checks.
- **Data Cleaning & Type Conversion:**
  - Dropped the redundant `rownames` column.
  - Converted `time` strings into UTC-aware `datetime64` objects.
  - Cast `winner` as a categorical feature and `number` as an ordered categorical feature (`none` < `small` < `big`).
- **Data Visualization:** Visual exploration using `matplotlib` and `seaborn`.

## Tech Stack

- Python
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

## Setup & Usage

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
