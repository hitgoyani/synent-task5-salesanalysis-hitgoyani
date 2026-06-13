# Task 5 - Sales Data Analysis

Synent Technologies Data Science Internship | Candidate ID: SYN/M2/IP1050

## Overview

This project analyzes sales data from the Superstore dataset to uncover patterns in revenue, product performance, and regional trends. The goal is to find insights that can help make better business decisions based on actual data.

## What We're Looking At

The Superstore dataset has about 10,000 sales records with information about orders, products, regions, and profits. We're using this data to figure out things like:

- What's the revenue doing month to month?
- Which products are selling the best?
- Which categories make the most money?
- How different are sales between regions?
- What products are actually profitable?

## Tools Used

We're using Python with standard data science libraries:
- **Pandas** - for working with the data
- **NumPy** - for calculations
- **Matplotlib & Seaborn** - for making charts
- **Jupyter** - for the analysis notebook

## Analysis Steps

1. Load and check the data
2. Fix data types and handle missing values
3. Look for duplicates
4. Create some new useful columns
5. Analyze monthly revenue trends
6. Break down sales and profit by category
7. Find the top selling products
8. Find the most profitable products
9. Look at regional performance
10. Put it all together and export the cleaned data

## Key Findings

### Monthly Revenue Trends

Revenue showed clear seasonal patterns with significant spikes toward the end of each year, indicating strong Q4 performance likely driven by holiday shopping.

![Monthly Revenue](images/monthly_revenue.png)

### Category-Wise Sales & Profit

Technology is the category that brings in the most sales and profit, followed by Office Supplies and Furniture.

![Category Sales](images/category_sales.png)

![Category Profit](images/category_profit.png)

### Top Selling Products

The Canon imageCLASS 2200 Advanced Copier is the top performer by sales revenue, followed by several other high-value technology and office equipment products.

![Top Products](images/top_products.png)

### Most Profitable Products

Profitability analysis reveals which products deliver the highest margins, with technology products consistently leading.

![Top Profit Products](images/top_profit_products.png)

### Regional Performance

Sales and profit vary significantly across regions. The analysis highlights which regions are performing well and which have room for improvement.

![Regional Sales](images/regional_sales.png)

![Regional Profit](images/regional_profit.png)

## What's Included

- Monthly revenue trends with charts
- Sales and profit broken down by category
- List of top selling products
- List of most profitable products
- Analysis by region
- 7+ charts showing the results
- A cleaned version of the dataset
- Business insights report (PDF)

## Project Files

The folder has:
- `notebook/sales_analysis.ipynb` - the main analysis
- `data/Sample - Superstore.csv` - the original data
- `data/cleaned_superstore.csv` - cleaned data after processing
- `images/` - all the charts we made
- `Task5_Report.pdf` - business insights report
- `requirements.txt` - what packages you need

## How to Use This

1. Install the packages: `pip install -r requirements.txt`
2. Open Jupyter: `jupyter notebook notebook/sales_analysis.ipynb`
3. Run through the cells to see the analysis

## Notes

The visualizations are all saved in the images folder, and you can find the cleaned data in the data folder if you want to do more with it. The notebook has comments explaining what each section does.

---

## Conclusion

The analysis revealed that Technology is the strongest-performing category in terms of both sales and profitability. Canon imageCLASS 2200 Advanced Copier emerged as the most valuable product. Regional and category-level insights can help businesses improve decision-making, optimize product strategies, and increase profitability.

---

## Author

Hit Goyani
B.Tech Information Technology

Synent Technologies Data Science Internship