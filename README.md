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
