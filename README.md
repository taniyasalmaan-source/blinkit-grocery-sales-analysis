# BlinkIT Grocery Sales Analysis

**Domain:** Retail & Grocery Sales Analytics  
**Project context:** Sapphire IQ  
**Analysis tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Project overview
This project analyses the supplied BlinkIT grocery dataset to understand product-category sales, outlet performance, data reliability and possible sales drivers. The work follows the four objectives in the project brief and converts the results into practical recommendations.

## Dataset
- **Rows:** 8,523
- **Columns:** 12
- **Unique item identifiers:** 1,559
- **Unique outlet identifiers:** 10
- **Fields:** item fat content, item identifier, item type, outlet establishment year, outlet identifier, outlet location type, outlet size, outlet type, item visibility, item weight, sales and rating.

The original dataset is stored in `data/` and has not been modified.

## Data preparation and quality checks
- Checked missing values, exact duplicate rows, distinct categories, numeric ranges and potential IQR outliers.
- Found **1,463 missing Item Weight values** (17.2%).
- Found **0 exact duplicate rows**.
- Standardized Item Fat Content labels in a separate analysis copy: `LF` and `low fat` to `Low Fat`; `reg` to `Regular`.
- Identified inconsistent Outlet Size labels within `OUT010`, `OUT017` and `OUT045`. These should be checked against the source system.
- Missing weights were not imputed because the dataset does not provide a verified replacement value.

## Key findings
1. Total recorded sales are **1,201,681.49** (the source does not specify a currency unit).
2. **Fruits and Vegetables** is the leading item type by total sales at **178,124.08**, followed by **Snack Foods** at **175,433.92**.
3. **Supermarket Type1** is the largest outlet-type contributor at **787,549.89**, representing **65.5%** of recorded sales.
4. **Tier 3** has the highest location-tier total at **472,133.03**; average sales per row are similar across location tiers.
5. Pearson correlations between Sales and Item Visibility, Item Weight and Rating are approximately **-0.0013**, **0.0271** and **0.0113**, respectively. These are weak linear associations and do not establish causation.

## Recommendations
- Protect availability of high-contributing product categories and review item-level performance before expanding assortment.
- Benchmark Supermarket Type1 outlets and share effective assortment and replenishment practices.
- Compare outlet tiers using average sales per record as well as total sales, so scale is not mistaken for productivity.
- Validate missing item weights and inconsistent outlet-size metadata.
- Request transaction-level data with dates, order status, payment, fulfilment and returns fields for a more complete operational analysis.

## Deliverables
- `analysis/BlinkIT_Grocery_Sales_Analysis.ipynb` — reproducible Python analysis.
- `outputs/BlinkIT_Grocery_Sales_Analysis.xlsx` — formatted analysis workbook with overview, product, outlet, data-quality, sales-driver and recommendation sheets, plus raw and cleaned data.
- `data/BlinkIT_Grocery_Data_Original.xlsx` — original source dataset, unchanged.

## Limitations
The supplied data has no transaction date, order status, payment method, fulfilment method, profit or customer identifier. Monthly trends, cancellation/return rates, payment and fulfilment analysis, profit metrics and customer-level conclusions therefore cannot be calculated from this dataset. Sales are reported in the source's numeric units; no currency symbol has been assumed.

## How to run
1. Open the notebook in Jupyter Notebook or VS Code.
2. Install dependencies listed in `requirements.txt`.
3. Run the cells from top to bottom.
