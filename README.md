# PLP Data Analysis Assignment 3

## Project Overview

This repository contains two data analysis engagements completed using Python, Pandas, NumPy, Google Colab and Excel.

## Engagement 1: Duka Electronics Sales Analysis

The analysis explores sales performance across five branches over a six-month period.

Key activities:
- Data exploration and analysis.
- Monthly and branch revenue comparisons.
- Premium online sales analysis for Nairobi and Mombasa.
- Excel analysis using formulas, XLOOKUP and PivotTables.
- Executive summary of findings.

Key findings:
- Total revenue: KES 71,792,500.
- Total orders: 1,000.
- Best-performing branch: Nairobi.
- Best-performing month: April.

## Engagement 2: Mobile-Money Agent Data Cleaning

This engagement focuses on identifying and correcting data-quality issues in mobile-money transaction records.

Key activities:
- Data-quality auditing.
- Duplicate removal.
- Standardisation of transaction types.
- Handling missing and invalid values.
- Outlier identification.
- Agent-register merging and county analysis.
- Weekly transaction analysis.
- Data privacy considerations.

## Repository Structure

- `duka_sales_exploration.ipynb` – Duka sales analysis.
- `agent_cleanup.ipynb` – Mobile-money data cleaning and analysis.
- `cleaning_pipeline.py` – Reusable cleaning function.
- `requirements.txt` – Python dependencies.
- `generate_data.py` – Data generation script.
- `outputs/` – Exported analysis results.
- `excel/` – Excel analysis workbook.

## Tools Used

- Python
- Pandas
- NumPy
- Google Colab
- Microsoft Excel
- GitHub

## Installation

Install the required dependencies using:

```bash
pip install -r requirements.txt
```
## Dataset Overview and Cleaning Results

### 1. Duka Electronics Sales Analysis

The Duka Electronics dataset contains 1,000 sales transactions covering six months, from January to June 2026.

**Dataset cleaning and analysis:**
- Initial records: 1,000
- Records after analysis: 1,000
- Duplicate records: 0
- Missing values: Checked during analysis.
- Total revenue: KES 71,792,500

The analysis examined branch performance, product revenue compared with units sold, monthly sales trends, and weekday versus weekend sales.

### 2. Mobile-Money Agent Transaction Cleaning

The mobile-money dataset contained transaction records linked to a register of 20 agents across different counties.

**Before and after cleaning:**

| Data quality measure | Result |
|---|---:|
| Initial transaction records | 612 |
| Records after cleaning | 600 |
| Duplicate transaction IDs removed | 12 |
| Missing amounts imputed | 20 |
| Missing amounts after cleaning | 0 |
| Missing dates after cleaning | 0 |
| Outliers flagged using IQR | 53 |
| Unknown agent records remaining | 7 |

The cleaning process involved removing duplicate transactions, standardising transaction types, converting transaction amounts to numeric values, imputing missing amounts using the median, standardising dates, and identifying outliers using the Interquartile Range (IQR) method.

The cleaned transactions were merged with the agent register to incorporate county information. Merge validation, county-level summaries, and weekly transaction summaries were produced.

### 3. Data Privacy

Transaction records may contain sensitive financial information. Data confidentiality was considered during the analysis. Personal identifiers should be protected, access restricted to authorised users, and reporting should use aggregated information to minimise the risk of identifying individual agents or customers.

### 4. Outputs and Deliverables

The project includes:
- Duka sales exploration notebook.
- Agent transaction cleaning notebook.
- Reusable data-cleaning pipeline.
- Cleaned agent transaction CSV file.
- Filtered Premium online orders CSV file.
- Excel branch summary workbook containing SUMIFS, XLOOKUP, and a PivotTable.
- Data Quality Report documenting cleaning activities and validation results.

### 5. Conclusion

The project demonstrates data cleaning, validation, exploratory data analysis, aggregation, data visualisation, spreadsheet analysis, and reporting using Python, pandas, NumPy, and Microsoft Excel.
