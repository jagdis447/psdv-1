# Power BI: Unlocking Data Insights with Interactive Visualizations

## Overview

This project demonstrates the use of **Microsoft Power BI** for analyzing restaurant business data and creating interactive visualizations. The dataset includes information related to restaurant sales, customer ratings, and revenue.

The objective is to understand how Power BI transforms raw data into meaningful insights using charts, filters, dashboards, and DAX (Data Analysis Expressions).

## Project Notebook

For the complete project explanation, visualizations, screenshots, and DAX formulas, refer to the Jupyter Notebook:

**[View Complete Jupyter Notebook](https://github.com/jagdis447/psdv-1/blob/master/posts/PowerBi_Blog.ipynb)**

## Project Demo

Watch the project demonstration on YouTube:

**[Watch Project Demo](https://www.youtube.com/watch?v=3kjkQrnONUE)**

## Key Features

- **Data Import:** Imported restaurant business data using CSV files.
- **Data Visualization:** Created interactive bar charts, line charts, and pie charts.
- **Filtering and Slicing:** Used filters to analyze specific categories and data.
- **DAX Calculations:** Applied DAX formulas to calculate important business metrics.
- **Interactive Dashboards:** Combined multiple visualizations for better data analysis.

## DAX Calculations

The following DAX calculations were explored:

| Calculation | Description |
|---|---|
| Total Sales | Calculates total sales using `SUM()`. |
| YoY Growth | Measures year-over-year sales growth. |
| Sales Rank | Ranks restaurants based on sales using `RANKX()`. |
| Profit Margin | Calculates profit margin using `DIVIDE()`. |
| High Sales | Filters restaurants with sales above ₹1,00,000. |
| Average Sales | Calculates average restaurant sales using `AVERAGE()`. |

### Sample DAX Formulas

**Total Sales**
```DAX
Total Sales = SUM(RestaurantData[Sales])
```

**Sales Rank**
```DAX
Sales Rank = RANKX(ALL(RestaurantData), RestaurantData[Sales], , DESC, DENSE)
```

**Profit Margin**
```DAX
Profit Margin = DIVIDE(RestaurantData[Profit], RestaurantData[Sales])
```

**Average Sales**
```DAX
Average Sales = AVERAGE(RestaurantData[Sales])
```

## Tools and Technologies

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- CSV Dataset

## Applications

- **Business Intelligence:** Tracking sales and revenue trends.
- **Finance:** Analyzing expenses and profits.
- **Marketing:** Monitoring campaign performance.
- **Retail:** Understanding inventory and customer trends.

## Learning Outcomes

Through this project, I learned how to:

1. Import and work with datasets in Power BI.
2. Create interactive visualizations and dashboards.
3. Apply filters and slicers for data analysis.
4. Use DAX formulas for calculating business metrics.
5. Present meaningful insights through visual reports.

## References

- [Power BI Official Documentation](https://learn.microsoft.com/en-us/power-bi/)
- [Power BI Tutorial for Beginners](https://youtu.be/NNSHu0rkew8)
- [DAX Guide](https://dax.guide/)
- [Microsoft Power BI YouTube Channel](https://www.youtube.com/c/mspowerbi/videos)

---

**Developed by: J083 GROUP**
