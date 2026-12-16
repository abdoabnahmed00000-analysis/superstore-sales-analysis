# Superstore Sales & Profitability Analysis (2014-2017)

An exploratory data analysis of the Sample Superstore retail dataset, aimed at finding what drives and what erodes profit, and turning the findings into an executive-ready report.

## Key Numbers

| Total Sales | Total Profit | Profit Margin | Total Orders |
|-------------|--------------|---------------|--------------|
| $2,297,200  | $286,397     | 12.47%        | 5,009        |

## Key Findings

- **Discounts hurt profit.** Discounts above 20% push average profit per order into negative territory.
- **Some sub-categories lose money.** Tables and Bookcases operate at a net loss, while Copiers, Phones, and Accessories lead in profit.
- **Regional gap.** The West region is the strongest profit driver, especially in Office Supplies and Technology.
- **Seasonality.** Sales peak strongly in Q4, but profit stays relatively flat across the year.

## Recommendations

1. **Cap discounts at 15%**, with manager approval required above that.
2. **Restructure Furniture** by bundling low-margin items with high-margin Technology products.
3. **Reallocate budget** toward the West and East regions.

## Repository Contents

| File | Description |
|------|-------------|
| `superstore_sales.ipynb` | Jupyter Notebook with the full analysis and visualizations |
| `Sample_-_Superstore.csv` | The dataset used |
| `Superstore_Executive_Report.pdf` | One-page executive report summarizing the findings |

## Tools & Libraries

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/abdoabnahmed00000-analysis/superstore-sales-analysis.git
   cd superstore-sales-analysis
   ```
2. Install the dependencies:
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```
3. Open the notebook:
   ```bash
   jupyter notebook superstore_sales.ipynb
   ```

## Report Preview

The full executive report is available in [`Superstore_Executive_Report.pdf`](Superstore_Executive_Report.pdf).

## Author

**abdoabnahmed00000-analysis**
[GitHub](https://github.com/abdoabnahmed00000-analysis)
