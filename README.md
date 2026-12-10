# Python | Fuel Economy

# Exploring Fuel Economy Trends:  2008 vs. 2018 Vehicle Data

A guided assignment covering data description, data cleaning, exploratory analysis, and visualization using two real EPA fuel-economy datasets.

# What this guide covers: 

● Datasets: all_alpha_08.csv (2008 model-year vehicles) and all_alpha_18.csv (2018 model-year vehicles) 

● Tools: Python, pandas, NumPy, matplotlib / seaborn (Jupyter Notebook) 

● Deliverable: a cleaned dataset, 5 original analysis questions with supporting evidence, at least 3 visualizations, and a written conclusion 

# Contents:

1. About the Data 

2. Column Dictionary 

3. Data Cleaning Guide (8 steps) 

4. Your Task: Analysis Questions & Conclusion 

5. Visualization Requirements 

6. Submission Checklist

import pandas as pd

import numpy as np

import matplotlib.pyplot as plt

import seaborn as sns

# 1 About the Data 

Both files come from the U.S. Environmental Protection Agency's (EPA) fuel economy testing program (the same data published at fueleconomy.gov). Each row describes one certified vehicle configuration — a specific make, model, engine, and drivetrain combination — along with how it performed on standardized fuel-economy and emissions tests.

There are two files because the EPA re-tests and re-publishes this data every model year, and testing standards, vehicle classes, and reporting formats change slightly over time. Comparing 2008 to 2018 lets you measure a full decade of change in engine technology, fuel economy, and emissions performance — but it also means the two files are not identical in shape or format, which is exactly why the cleaning stage in Section 3 matters.

# File | Model year | Rows | Columns

all_alpha_08.csv | 2008 | 2,404 | 18

all_alpha_18.csv | 2018 | 1,611 | 18 

* A note before you start:

Each file also includes vehicles certified for sale in different regions (e.g. federal vs. California standards), which means the same physical vehicle can appear more than once. You'll need to decide how to handle this — the guide in Section 3 walks you through one reasonable approach.

# 2 Column Dictionary 

The tables below describe every column as it appears in the raw files, before cleaning. Columns marked Shared appear (functionally) in both files. Columns marked 2008 only or 2018 only exist in just one file — you'll decide in Section 3 whether to keep, rename, or drop them. 

# Shared columns (in both files) 

# Column | Meaning

Model | Vehicle make and model, e.g. "ACURA MDX". 

Displ | Engine displacement in liters (engine size), e.g. 3.7. 

Cyl | Number of cylinders. In the 2008 file this is stored as text like "(6 cyl)"; in 2018 it's numeric. 

Trans | Transmission type and number of gears/speeds, e.g. "Auto-S5". 

Drive | Drivetrain: 2WD (two-wheel drive), 4WD (four-wheel drive), etc. 

Fuel | Fuel type: Gasoline, Diesel, Ethanol, or a combined type like "ethanol/gas" for flex-fuel vehicles. 

Veh Class | EPA vehicle size/type class, e.g. SUV, midsize car, pickup. 

Air Pollution Score | EPA smog rating (higher is cleaner). 

City MPG / Hwy MPG / Cmb MPG | Fuel economy in miles per gallon for city driving, highway driving, and a combined estimate. 

Greenhouse Gas Score | EPA rating of greenhouse gas emissions (higher is cleaner). 

SmartWay | Whether the vehicle is EPA SmartWay certified as environmentally friendly: yes / no / elite.

# 2018-only columns 

# Column | Meaning

Cert Region | Region the vehicle is certified to be sold in (CA or FA) — equivalent to "Sales Area" in 2008. 

Stnd Description | Plain-text description of the emission standard.

Comb CO2 | Combined CO2 emissions in grams per mile.

* TIP Column names in the raw files use spaces and mixed capitalization (e.g. "Air Pollution Score"). You'll standardize these to lowercase, underscore-separated names (e.g. air_pollution_score) in Section 3 so both files can be combined and referenced consistently in code.

# 3 Data Cleaning Guide 

Work through these eight steps in order, on both dataframes. After each step, re-check .shape, .info(), and .head() so you can see exactly what changed. Don't skip ahead — later steps assume earlier ones are done. 

# Step 1  Assess before you touch anything 

Load both CSVs into dataframes and inspect them: shape, column dtypes, missing values per column, duplicate rows, and the unique values in key categorical columns (Fuel, SmartWay, Sales Area / Cert Region).

* Why: You can't plan a cleaning strategy until you know what's actually wrong — wrong dtypes, missing values, duplicates, or inconsistent categories. 

df_08 = pd.read_csv

df_18 = pd.read_csv

print(df_08.shape)

df_08.head()

print(df_18.shape)

df_18.head()

df_08.info()

df_18.info()

df_08.isnull().sum()

df_18.isnull().sum()

df_08.duplicated().sum()

df_18.duplicated().sum()

df_08.dtypes

df_18.dtypes

print("2008 Fuel values:", df_08['Fuel'].unique())

print("2018 Fuel values:", df_18['Fuel'].unique())

print()

print("2008 SmartWay values:", df_08['SmartWay'].unique())

print("2018 SmartWay values:", df_18['SmartWay'].unique())

print()

print("2008 Sales Area values:", df_08['Sales Area'].unique())

print("2018 Cert Region values:", df_18['Cert Region'].unique())

# Step 2  Drop columns that don't help you compare years 

Some columns exist in only one file and aren't needed for a year-over-year comparison (e.g. Stnd, Underhood ID in both; FE Calc Appr, Unadj Cmb MPG in 2008 only; Stnd Description, Comb CO2 in 2018 only). Drop these from each dataframe. 

* Why: Fewer, more relevant columns make the two datasets easier to align and compare. 

# Step 3  Standardize column names 

Rename "Sales Area" to "Cert Region" in the 2008 data so both files use the same name for the same concept. Then reformat every column name: strip extra whitespace, convert to lowercase, and replace spaces with underscores. 

* Why: Consistent, code-friendly column names let you write logic once and apply it to both dataframes. 

# Step 4  Pick one certification region and drop the column 

Filter both dataframes down to rows where cert_region == 'CA', then drop the cert_region column entirely. 

* Why: California applies stricter emissions standards, so its records include every vehicle sold nationally plus some California-only models — using one region avoids counting the same vehicle twice under two different standards. 

# Step 5  Handle missing values and duplicate rows 

Drop rows containing missing values, then drop exact duplicate rows, in both dataframes. Confirm with isnull().sum() and duplicated().sum() that both are now zero. 

*Why: Missing or duplicated records would distort averages, counts, and any comparison you make later. 

# Step 6  Fix data types 

Several numeric-looking columns are actually stored as text. Convert air_pollution_score and greenhouse_gas_score to numeric types. For cyl, the 2008 file stores values like "(6 cyl)" as text — extract just the digits before converting to an integer. 

* Why: Text-typed numbers can't be averaged, sorted numerically, or plotted correctly until they're converted. 

# Step 7  Split combined-fuel rows in two 

Look for rows where fuel contains a slash, like "ethanol/gas". These vehicles were tested on two fuels, so several columns (fuel, city_mpg, hwy_mpg, cmb_mpg, air_pollution_score, greenhouse_gas_score) actually hold two slash-separated values in one cell, e.g. "19/15". Split each such row into two separate rows — one using the value before the slash, one using the value after — then remove 
the original combined rows and add the split ones back in. 

*Why: One row should represent one fuel configuration. Leaving slash-separated values in place would make those cells impossible to analyze numerically. 

# Step 8  Re-check everything 

After splitting, re-convert the affected columns to numeric types (the split values are still text), then confirm the two dataframes have matching dtypes column-by-column, no missing values, and no duplicates. 

* Why: A quick final check catches anything the earlier steps missed before you move on to analysis. 

# 4 Your Task: Analysis Questions & Conclusion 

Using your two cleaned dataframes, write 5 original analysis questions and answer each one using code, numbers, and/or plots. These should be your own questions — not simply restating a column definition. 

# A good analysis question usually: 

● Compares something — between 2008 and 2018, between fuel types, between vehicle classes, etc. 

● Can actually be answered with the columns you have (don't ask about data that isn't there). 

● Has a clear metric attached (an average, a count, a percentage, a correlation) rather than a vague impression. 

● Is specific enough that someone else could reproduce your answer from your code. 

# Themes you might draw your 5 questions from These are starting points to help you form your own questions — not the questions themselves: 

■ Fuel economy over time — how city, highway, or combined MPG shifted from 2008 to 2018, overall or within a specific vehicle class. 

■ Emissions and environmental scores — how greenhouse gas or air pollution scores changed, or how they relate to engine size/cylinder count. 

■ Engine characteristics — the relationship between displacement, cylinder count, and fuel economy or emissions. 

■ Fuel type differences — how gasoline, diesel, hybrid, or alternative-fuel vehicles compare on any metric above. 

■ SmartWay certification — what share of vehicles are SmartWay-certified in each year, and whether certified vehicles perform differently. 

■ Vehicle class trends — which vehicle classes (SUV, sedan, pickup, etc.) improved the most or least. 

*TIP Don't force all 5 questions into one theme. A stronger submission usually pulls from at least 3-4 different themes above. 

# Conclusion 

After answering your 5 questions, write a short conclusion (roughly half a page) that: 

● Summarizes the 2-3 most important findings across your questions, in plain language. 

● Notes any limitation in the data or your approach (e.g. only California-certified vehicles were kept, or a small sample size for a particular fuel type). 

● States one thing you'd want to investigate further with more data or more time. 

# 5 Visualization Requirements 

Your submission must include at least 3 visualizations made with matplotlib and/or seaborn, each one supporting at least one of your 5 analysis questions. 

# Every visualization must have: 

● A clear, descriptive title. 

● Labeled axes with units where relevant (e.g. "Combined MPG", not just "cmb_mpg"). 

● A chart type that fits the data — don't use a line chart for unordered categories, or a pie chart for more than a handful of slices. 

● A one- or two-sentence caption underneath explaining what it shows. 

# Chart types to consider 

# Chart type | Good for 

Bar chart | Comparing an average or count across categories, e.g. average combined MPG by year, or by fuel type.

Histogram | Showing the distribution of a single numeric column, e.g. how greenhouse gas scores are spread out. 

Scatter plot | Showing the relationship between two numeric columns, e.g. displacement vs. combined MPG. 

Box plot | Comparing the spread of a numeric column across several categories, e.g. MPG by vehicle class.

Count plot | Showing how many vehicles fall into each category, e.g. number of vehicles per fuel type per year. 

* TIP At least one of your 3 visualizations should directly compare 2008 to 2018 — that comparison is the core purpose of this dataset. 

# 6 Submission Checklist 

● Both dataframes are cleaned: matching column names, no missing values, no duplicates, correct dtypes. 

● Combined-fuel rows have been split so each row represents a single fuel configuration. 

● 5 original analysis questions are written out, each with supporting code and/or numbers. 

● At least 3 visualizations are included, each titled, labeled, and captioned. 

● A written conclusion summarizes key findings and at least one limitation. 

● The notebook runs top to bottom without errors.
