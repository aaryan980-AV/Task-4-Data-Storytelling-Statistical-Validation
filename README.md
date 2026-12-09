# Task 4: Data Storytelling & Statistical Validation

Sales analytics, customer segmentation analysis, and statistical hypothesis validation using Python, Power BI, and stakeholder presentation storytelling (**ApexPlanet Data Analytics Internship — Task 4**).

## Repository Structure

```text
Task-4-Data-Storytelling-Statistical-Validation/
│
├── Dataset/
│   ├── Sales_Data.csv
│   └── Customer_Segmentation.csv
│
├── Notebook/
│   └── Task_4.ipynb
│
├── Presentation/
│   └── Final_Presentation.pptx
│
├── Results/
│   └── Hypothesis_Testing_Summary.csv
│
├── Dashboard/
│   └── Power_BI_Dashboard.pbix
│
├── Screenshots/
│
└── README.md
```

## Datasets

- **`Dataset/Sales_Data.csv`**: Cleaned transaction-level sales dataset (`1,000` rows, `16` columns) including `Order_ID`, `Order_Date`, `Customer_ID`, `City`, `Product`, `Category`, `Quantity`, `Unit_Price`, `Total_Sales`, `Month`, `Year`, `Month_Name`, and `Calculated_Sales`.
- **`Dataset/Customer_Segmentation.csv`**: Customer-level RFM segmentation dataset (`947` unique customers) with `Recency`, `Frequency`, `Monetary`, `R_Score`, `F_Score`, `M_Score`, `RFM_Score`, and `Segment` (`Potential Loyalists`, `Regular Customers`, `At Risk`, `Champions`, `Loyal Customers`).

## Key Findings (`Notebook/Task_4.ipynb`)

- **Total Revenue:** `139,399,439.65`
- **Unique Customers:** `947`
- **Distinct Orders:** `992`
- **Average Order Value:** `140,523.63`
- **Top Performing City:** `Patna` (`20,826,584.43`)
- **Highest Sales Month:** `2025-03` (`13,059,899.94`)

### Revenue by Customer Segment

| Segment | Total Sales |
| --- | ---: |
| Potential Loyalists | 47,844,033.41 |
| Regular Customers | 39,368,120.04 |
| At Risk | 38,602,096.93 |
| Champions | 10,087,602.81 |
| Loyal Customers | 3,497,586.46 |

## Statistical Validation (`Results/Hypothesis_Testing_Summary.csv`)

Welch's two-sample *t*-test (`equal_var=False`, $\alpha = 0.05$) comparing order-level `Total_Sales` between the top two revenue cities (**Patna** vs. **Kolkata**):

| Metric | Value |
| --- | --- |
| City 1 | Patna (`148` orders, mean `140,720.17`) |
| City 2 | Kolkata (`132` orders, mean `143,063.25`) |
| Mean Difference | `-2,343.09` |
| T-statistic | `-0.1701` |
| P-value | `0.8650` |
| 95% Confidence Interval | `[-29,457.20, 24,771.02]` |
| Significance Level | `0.05` |
| Result | **Not Significant** (Fail to reject $H_0$) |

## Running the Notebook

1. Open `Notebook/Task_4.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Ensure Python packages `pandas`, `numpy`, `matplotlib`, `seaborn`, and `scipy` are installed.
3. Run cells sequentially; relative paths point to `../Dataset/` and `../Results/`.

## Deliverables Status

- `Dataset/Sales_Data.csv`, `Dataset/Customer_Segmentation.csv`, `Notebook/Task_4.ipynb`, `Presentation/Final_Presentation.pptx`, and `Results/Hypothesis_Testing_Summary.csv` are included.
- Add `Power_BI_Dashboard.pbix` inside `Dashboard/` and dashboard/chart captures inside `Screenshots/` before pushing if applicable.
