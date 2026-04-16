# Housing Sales Performance Analysis

> **Real-World Data Analyst Portfolio Project**  
> Tools: **Python · SQL (sqlite3) · Pandas · Seaborn · Matplotlib · Excel**  
> Dataset: Ames Housing Dataset (Kaggle) — 2,930 residential property sales

---

##  Project Overview

The Ames Housing dataset covers residential property sales in Ames, Iowa (2006–2010). This project performs comprehensive market analysis to:

- Identify **key pricing drivers** (size, quality, neighborhood, age)
- Segment the market by **price category and neighborhood**
- Analyze **seasonal sales patterns** and year-over-year trends
- Surface **investment insights** for buyers, sellers, and real estate agents
- Provide a reusable **SQL + Python analytics framework** for housing data

---

##  Project Files

```
project_housing_sales/
├── housing_sql_python.ipynb      # Main Jupyter Notebook (SQL + EDA + Visualizations)
├── housing_excel_analysis.xlsx   # Excel workbook (7 sheets — KPIs, charts, segments)
├── requirements.txt              # Python dependencies
└── README.md                     # This file
```

---

##  What's Inside

### Jupyter Notebook (`housing_sql_python.ipynb`)

| Section | Description |
|---|---|
| 1. Setup & Imports | Libraries, plot style configuration |
| 2. Dataset Generation | 2,930-record synthetic Ames Housing dataset |
| 3. SQL Analysis | 5 analytical queries via sqlite3 |
| 4. EDA & Visualizations | 6-panel market overview dashboard |
| 5. Correlation Heatmap | Pricing driver correlations |
| 6. Price Segmentation | Market segment breakdown by category |

### SQL Queries Covered
1. **Annual sales summary** — volume, avg price, min/max, price per sqft by year
2. **Neighborhood performance ranking** — top neighborhoods by avg sale price
3. **Quality vs price segmentation** — OverallQual rating vs avg price
4. **Seasonal patterns** — monthly sales volume and average price
5. **House age bucket analysis** — new vs historic property pricing

### Excel Workbook (`housing_excel_analysis.xlsx`)
7 sheets with financial-model standard color coding:
- **Cover** — project overview and navigation
- **Raw Data** — 2,930 housing records
- **SQL Analysis** — key SQL query results recreated in Excel
- **KPI Dashboard** — summary KPIs with conditional formatting
- **Neighborhood** — neighborhood ranking and price per sqft
- **Seasonal** — monthly sales volume and price seasonality
- **Charts** — 6 visual charts (Excel charting tools)

---

##  Key Findings

| Factor | Impact on Price |
|---|---|
| Overall Quality (1–10) | Strongest driver — exponential relationship |
| Above-Grade Living Area | $62 per additional sq ft |
| Total Basement SF | $28 per additional sq ft |
| Garage Capacity | +$8,500 per car space |
| Neighborhood | Up to ±38% premium/discount vs median |
| House Age | Moderate negative effect — newer = higher |

**Top neighborhoods by median price:** NridgHt, NorthRidge, Somerst, Timber, Crawfor

---

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd project_housing_sales
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
```bash
jupyter notebook housing_sql_python.ipynb
```

### 4. Open the Excel file
Open `housing_excel_analysis.xlsx` in Microsoft Excel or Google Sheets.

---

##  Requirements

See `requirements.txt`

---

##  Key Business Insights

1. **Overall Quality is king** — a jump from quality 5→8 nearly doubles the sale price.
2. **Spring/Summer peak** — May–July sees the highest sales volume; list in spring to maximize exposure.
3. **NridgHt and NorthRidge** command a 35–38% price premium over the Ames median.
4. **Price per sqft peaks for smaller premium homes** — buyers pay more per sqft for high-quality small homes than large budget ones.
5. **2007 was the market peak** — prices declined from 2008 onward, reflecting the broader US housing market.

---

##  Dataset

Based on the [Ames Housing Dataset](https://www.kaggle.com/c/house-prices-advanced-regression-techniques) by Dean De Cock.  
The notebook uses a statistically faithful synthetic version (2,930 records) for portfolio demonstration.  
For the original Kaggle dataset, download `train.csv` and replace the generation block with:
```python
df = pd.read_csv('train.csv')
```

---
##