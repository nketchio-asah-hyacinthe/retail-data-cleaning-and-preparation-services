#  # Retail Data Cleaning and Preparation Services

A practical retail data preparation project demonstrating how to assess data quality, clean a dataset, and prepare features for analysis or machine learning.

## Project overview

The notebook works with a synthetic retail product dataset containing product category, price, rating, stock status, and discount. It examines missing values and duplicates, applies cleaning decisions, engineers features, and exports a prepared CSV.

## What the project covers

- Dataset structure, data types, summary statistics, missingness, and duplicate checks
- Duplicate removal and missing-value treatment
- One-hot encoding of product category and stock status
- Price normalization, discount standardization, and discount binning
- Final validation and CSV export

## Results

The notebook reports 4,362 input rows and 15 exact duplicate rows. After dropping duplicate rows and removing records missing `Category`, `Rating`, or `Stock`, 622 rows remain. Missing `Price` and `Discount` values in those remaining rows are filled with their medians. The prepared output has 12 columns, no missing values, and no duplicate rows.
