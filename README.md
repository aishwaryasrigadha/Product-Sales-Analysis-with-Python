# Amazon Electronics Data Analysis

An exploratory data analysis project on Amazon electronics rating data
using Python, Pandas, NumPy, Matplotlib, and Seaborn, with a Power BI
dashboard for reporting.

## Project Overview

This project explores an Amazon electronics dataset containing user
ratings, product identifiers, product categories, brands, and
timestamps. The analysis focuses on rating patterns and how
rating-record activity varies across years, months, brands, and product
categories.

The project includes two Jupyter notebooks for Python-based analysis and
a Power BI report (`DASHBOARDS.pbix`) for dashboard-based exploration.

> **Important:** The dataset contains rating records, not order or
> transaction records. Counts of ratings are used as a proxy for
> activity in the notebooks. They should not be interpreted as confirmed
> units sold, sales volume, revenue, or profit.

## Objectives

-   Load and inspect the Amazon electronics dataset.
-   Examine dataset dimensions, column types, unique values, missing
    values, and duplicate records.
-   Explore the distribution of product ratings.
-   Analyze rating-record activity by year and month.
-   Compare rating activity across brands and product categories.
-   Identify brands and categories with higher or lower numbers of
    rating records.
-   Create visualizations to communicate the patterns found in the data.

## Dataset

The dataset is publicly available on Kaggle:

**[Amazon Electronics Dataset --
Kaggle](https://www.kaggle.com/datasets/edusanketdk/electronics)**

The notebooks use fields including:

  Column         Description
  -------------- ---------------------------------------------
  `user_id`      User identifier
  `item_id`      Product/item identifier
  `rating`       User rating
  `timestamp`    Date associated with the rating
  `category`     Product category
  `brand`        Product brand
  `year`         Year extracted from the timestamp
  `month`        Month extracted from the timestamp
  `model_attr`   Model attribute included in the source data
  `user_attr`    User attribute included in the source data
  `split`        Dataset split indicator

The exact columns available can vary between the original source file
and the prepared data used in each notebook.

## Tools & Technologies

-   **Python** -- data analysis
-   **Pandas** -- data loading, cleaning, grouping, and transformation
-   **NumPy** -- numerical operations
-   **Matplotlib** -- data visualization
-   **Seaborn** -- statistical and categorical plots
-   **Jupyter Notebook** -- interactive analysis
-   **Power BI Desktop** -- dashboard/report (`.pbix`)
-   **CSV** -- dataset format

## Project Workflow

### 1. Data loading and inspection

-   Imported the Python libraries required for analysis.
-   Loaded the CSV dataset into Pandas.
-   Inspected the first and last records.
-   Checked the dataset shape, column information, and data types.
-   Generated descriptive statistics and unique-value counts.

### 2. Data preprocessing

-   Converted the timestamp column to a datetime format for time-based
    analysis.
-   Converted identifier fields to string types where appropriate.
-   Checked for missing values and duplicate records.
-   Created year and month features from the timestamp.
-   Removed missing records in the preprocessing workflow where
    applicable.

### 3. Exploratory data analysis

The notebooks investigate questions such as:

1.  How are user ratings distributed?
2.  Which year has the highest number of rating records?
3.  Which brands have the highest rating-record counts overall?
4.  Which brands have the lowest rating-record counts?
5.  How do brand-level rating counts compare across selected years
    (2015--2018)?
6.  Which month has the highest number of rating records?
7.  Which product categories have the highest and lowest rating-record
    counts?
8.  How are rating records distributed across product categories?

### 4. Data visualization

The analysis uses:

-   Count plots for rating distributions.
-   Year-wise and month-wise count plots.
-   Brand-level comparisons.
-   Category-level comparisons.
-   Pie charts for category-wise rating-record distribution.

### 5. Power BI dashboard

The repository includes `DASHBOARDS.pbix`. Open this file in Power BI
Desktop to view the report. If Power BI cannot locate the source data,
update the file path to the downloaded dataset and refresh the report.

## Findings Noted During the Analysis

The notebooks report the following patterns in the analyzed rating
records:

-   **2015** has the highest number of rating records among the years
    examined.
-   **January** has the highest number of rating records among the
    months.
-   **Bose** and **Logitech** are among the brands with the highest
    rating-record counts.
-   **Headphones** is identified as the category with the highest
    rating-record count.
-   **Security & Surveillance** is identified as the category with the
    lowest rating-record count.
-   **EINCAR** and **DURAGADGET** are identified among the brands with
    the lowest rating-record counts.

These observations describe the notebook's rating-count analysis. They
do not establish actual sales performance.

## Repository Structure

``` text
Amazon-Electronics-Data-Analysis/
│
├── README.md
├── Product_Sales_Analysis.ipynb
├── Sales_Analysis.ipynb
├── DASHBOARDS.pbix
└── .gitignore
```

The CSV dataset files are not included in this repository because of
GitHub's browser upload size limit. Download the dataset directly from
Kaggle before running the notebooks.

## How to Run the Project

### 1. Clone the repository

``` bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Download the dataset

Download the Amazon Electronics dataset from:

[Amazon Electronics Dataset --
Kaggle](https://www.kaggle.com/datasets/edusanketdk/electronics)

Extract the CSV file and place it in the project directory. The
notebooks expect the dataset file to be named `electronics.csv`; update
the file path in the notebook if your downloaded filename or location is
different.

### 3. Install dependencies

``` bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Run the notebooks

``` bash
jupyter notebook
```

Open `Product_Sales_Analysis.ipynb` or `Sales_Analysis.ipynb` and
execute the cells.

### 5. Open the Power BI report

Open `DASHBOARDS.pbix` in Power BI Desktop. If prompted, update the data
source path to the local CSV file and refresh the report.

## Notes & Limitations

-   The dataset contains ratings and timestamps, not verified purchase
    transactions.
-   A larger number of rating records may indicate more user rating
    activity, but does not necessarily mean more products were sold.
-   The analysis does not calculate sales revenue, profit, or units
    sold.
-   The notebooks have overlapping analysis and may use different
    preprocessing steps or subsets of the source data. Run the notebooks
    to verify results in your environment.
-   The Power BI report is provided as a `.pbix` file; its visuals and
    measures can be inspected directly in Power BI Desktop.

## Author

**AISHWARYA SRIGADHA**

------------------------------------------------------------------------

Thank you for visiting this project. Suggestions and feedback are
welcome.
