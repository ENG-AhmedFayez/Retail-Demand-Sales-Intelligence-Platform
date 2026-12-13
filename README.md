
<p align="center">
  <a href="https://github.com/ENG-AhmedFayez/Retail-Demand-Sales-Intelligence-Platform/blob/main/assets/project-overview.webp">
    <img src="https://github.com/ENG-AhmedFayez/Retail-Demand-Sales-Intelligence-Platform/raw/main/assets/project-overview.webp" alt="Retail Demand & Sales Intelligence Platform - Project Infographic" width="100%">
  </a>
</p>




---

# Retail Demand & Sales Intelligence Platform

A retail analytics and demand-forecasting project built using the Walmart M5 dataset. The platform helps explore which products, categories, stores, regions, and periods generate sales, and estimates the number of units a product may sell in a specific store during the following week.

**Live application:** https://retail-demand-sales-intelligence-platform.streamlit.app/

---

## 1. Project Overview

Retail businesses often have large amounts of historical sales data but still struggle to answer practical questions:

- Which products and categories contribute most to revenue?
- Which stores and states have the strongest sales performance?
- How does demand change across months and seasons?
- How many units is a specific product expected to sell in a specific store next week?

This project combines data preparation, exploratory data analysis (EDA), SQL database design, regression modeling, model evaluation, and an interactive application.

### Main features

- Interactive sales dashboard with filters for state, store, category, department, product, and date.
- Sales and revenue analysis by product, category, store, region, and time.
- Seasonal and weekly demand analysis.
- Next-week unit-sales prediction for a selected product and store.
- Price simulation to explore how changing the planned price affects the model's prediction.
- Comparison of regression models and simple forecasting baselines.

## 2. Dataset

The project uses the **Walmart M5 Forecasting** dataset, specifically the *M5 Forecasting Parquet and Aggregations* version published on Kaggle.

Dataset source: https://www.kaggle.com/datasets/tbierhance/m5-forecasting-parquet-and-aggregations

The selected data covers:

- 105 top-selling products.
- 10 stores across three US states: California (CA), Texas (TX), and Wisconsin (WI).
- Weekly sales from January 2011 to May 2016.
- 277 complete weeks after removing the incomplete first and last weeks.
- 290,850 product-store-week sales records in the prepared analysis dataset.

The source data is provided through three CSV files:

| File | Description |
|---|---|
| `data/weekly_sales_items_top105.csv` | Weekly unit sales for the selected products and stores. |
| `data/sell_prices_top105.csv` | Product selling prices by store and week. |
| `data/calendar.csv` | Calendar information, dates, events, and SNAP indicators. |

**Data note:** The dataset contains product IDs rather than descriptive product names. The analysis therefore uses product codes. The Kaggle dataset page identifies its license as unknown; the dataset is included for educational/coursework use in this project.

## 3. Project Workflow

1. **Data loading and preparation:** Load the sales, price, and calendar files; inspect missing values and duplicates; align the data by week, store, and product; remove incomplete boundary weeks; and calculate revenue where a valid price is available.
2. **Exploratory data analysis:** Examine revenue and units sold across products, categories, stores, states, and time periods. Study seasonal patterns and price-related differences.
3. **SQL database:** Store the prepared data in a SQLite database named `sales.db`.
4. **Feature engineering:** Prepare historical sales features (lags and rolling averages) together with product, store, price, and calendar information.
5. **Regression modeling:** Train and compare regression models using a chronological train/test split.
6. **Application and reporting:** Present the analysis and forecasting results through the Streamlit application, dashboard, and project report.

## 4. Database Structure

The SQLite database contains four related tables:

| Table | Contents |
|---|---|
| `stores` | Store identifiers and state/region information. |
| `items` | Product identifiers, departments, and categories. |
| `weeks` | Week/date information, event days, and SNAP-related information. |
| `sales` | Store, product, week, units sold, price, and revenue records. |

The sales table is connected to the related dimension tables using keys. SQL queries aggregate revenue and units sold by product, category, store, state, and year.

The database can be rebuilt by running the analysis notebook from top to bottom.

## 5. Machine Learning

### Prediction objective

The model predicts **the number of units sold next week for a particular product in a particular store**. This is a regression task because the target is a numeric sales quantity.

### Input features

The feature set includes:

- Store, state, product, department, and category identifiers.
- Week of year and month.
- Event-day and SNAP-day information.
- Planned selling price.
- Previous sales values (including recent weekly lags and the corresponding week from the previous year).
- The average sales over the previous four weeks.

Historical sales features are aligned by calendar week rather than relying only on row order. The target week's actual sales are not used as an input.

### Models compared

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

The models are compared with simple forecasting baselines, including using last week's sales, the same week from the previous year, and the average of the previous four weeks.

The evaluation uses a chronological split: older observations for training and the most recent 52 weeks for testing. Gradient Boosting was selected based on its lowest RMSE in the reported experiment. Its improvement over the strongest simple baseline is useful but modest, so predictions should support, not replace, business judgment.

## 6. Technologies and Libraries

| Technology / library | Purpose |
|---|---|
| Python | Main programming language. |
| Pandas | Loading, cleaning, transforming, and aggregating tabular data. |
| NumPy | Numerical operations. |
| SQLite / `sqlite3` | Relational database storage and SQL queries. |
| Scikit-learn | Regression models and evaluation metrics. |
| Matplotlib | Exploratory charts and visual analysis. |
| Plotly | Interactive charts and dashboard visualizations. |
| Jupyter Notebook | Running and documenting the analysis workflow. |
| MLflow | Tracking model experiments and logged model artifacts in the MLflow notebook/workflow. |
| Streamlit | Web application interface (used by the deployed application). |

The notebooks also use Python standard-library modules such as `json` and `pathlib`.

## 7. Repository Structure

```text
retail-sales-intelligence/
├── data/
│   ├── calendar.csv
│   ├── sell_prices_top105.csv
│   └── weekly_sales_items_top105.csv
├── analysis.ipynb
├── analysis_with_mlflow.ipynb
├── NootBook.ipynb
├── dashboard.html
├── sales.db
├── mlflow.db
├── mlruns/
├── report.docx
├── M5-Retail-Demand-Presentation-351d5b16.pptx
├── m5-study-ar-307d49f5.pdf
├── requirements.txt
└── README.md
```

`analysis.ipynb` contains the main documented workflow for data preparation, database creation, SQL analysis, EDA, regression comparison, and dashboard generation. The other notebooks contain related versions of the analysis and MLflow experiment workflow.

## 8. Installation and Running the Project

### Requirements

- Python 3.9 or later is recommended.
- pip
- Jupyter Notebook

### Step 1: Download or clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd retail-sales-intelligence
```

If you downloaded the project as a ZIP file, extract it and open a terminal in the project folder.

### Step 2: Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### Step 3: Install the required libraries

```bash
pip install -r requirements.txt
```

The notebooks use MLflow as well. If it is not listed in the supplied requirements file, install it with:

```bash
pip install mlflow
```

### Step 4: Run the analysis notebook

```bash
jupyter notebook
```

Open `analysis.ipynb`, then choose **Kernel → Restart & Run All**.

The notebook reads the CSV files from the `data/` directory, performs the analysis, and rebuilds the SQLite database and generated dashboard outputs.

### Step 5: Open the generated dashboard

Open `dashboard.html` in a web browser. It is a standalone HTML dashboard and can be opened directly.

## 9. Using the Deployed Streamlit Application

The project is also available online:

**https://retail-demand-sales-intelligence-platform.streamlit.app/**

The application provides four main areas:

1. **Dashboard:** Explore sales KPIs, charts, and filtered sales performance.
2. **Next-week forecast:** Select a store and product, provide the relevant planned inputs, and view the predicted units and revenue.
3. **Price simulator:** Change the planned price and compare the resulting model predictions.
4. **Model evaluation:** Review model comparisons, evaluation metrics, category-level errors, and actual-versus-predicted results.

The deployed application runs on Streamlit Community Cloud. It may take a short time to wake up after a period of inactivity.

**Important:** The ZIP archive used to prepare this README contains the analysis notebooks and generated project artifacts, but it does not contain the Streamlit entry-point file (`app.py`). Therefore, the online application can be opened using the link above, while running that exact Streamlit app locally requires adding the app source file and its application-specific dependencies to the repository.

## 10. Team Members and Contributions

The following responsibilities are taken from the project's presentation.

### Ahmed — Data Cleaning, Descriptive Analysis, and Feature Engineering

- Prepared and cleaned the source sales, calendar, and price data.
- Handled incomplete weeks and missing price information.
- Performed descriptive analysis and produced the main analytical figures used in the report and dashboard.
- Created the model feature table, including historical sales lags and the four-week average.
- Handed over the prepared data and engineered features for model training.

### Mohamed Farid — Database Design and SQL Queries

- Designed and created the SQLite database.
- Structured the database into four related tables: `stores`, `items`, `weeks`, and `sales`.
- Defined the relationships and keys between the tables.
- Prepared SQL queries to calculate sales and revenue metrics across products, categories, stores, states, and time.
- Delivered the database and query outputs used by the analysis and application.

### Karim Osama — Model Training and Evaluation

- Developed the regression modeling workflow for next-week unit-sales prediction.
- Compared three regression models: Linear Regression, Random Forest, and Gradient Boosting.
- Evaluated the models against simple forecasting baselines using the same chronological test period.
- Reviewed MAE, RMSE, and R² results and selected Gradient Boosting based on the lowest RMSE in the reported experiment.
- Prepared the selected model and result artifacts for use by the application.

### Abdel Moneim — Streamlit Application, Report, and Project Defence

- Developed the Streamlit application and connected the project outputs to its user interface.
- Implemented the application screens for the dashboard, next-week forecast, price simulation, and model evaluation.
- Prepared the written project report and presentation.
- Prepared the project explanation and defence material for the final discussion.

## 11. Main Project Deliverables

- Prepared retail sales dataset.
- SQLite relational database (`sales.db`).
- SQL queries and exploratory analysis notebooks.
- Regression models and evaluation results.
- Interactive HTML dashboard.
- Deployed Streamlit application.
- Written project report and presentation.

## 12. Limitations

- The analysis covers a selected sample of 105 top-selling products and 10 stores, not the full Walmart catalog.
- Product names are not available in the selected data; product IDs are used.
- The model is evaluated on one chronological test period.
- The model's forecast error is still meaningful at product-store-week level, so predictions should be treated as decision support rather than guaranteed sales.
- The dataset's published license is listed as unknown; use it in accordance with the source's terms.

---

**Project:** Retail Demand & Sales Intelligence Platform  
**Application:** https://retail-demand-sales-intelligence-platform.streamlit.app/
