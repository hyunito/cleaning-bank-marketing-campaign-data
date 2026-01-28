# Cleaning Bank Marketing Campaign Data

This project involves cleaning and restructuring a dataset from a bank's marketing campaign. The goal was to take raw, messy data and transform it into three clean, relational CSV files: `client.csv`, `campaign.csv`, and `economics.csv`, making it ready for a database or further analysis.

## 📊 Project Overview
Bank marketing campaigns often result in large datasets containing client demographics, campaign interaction details, and economic indicators. This project focuses on the **Data Cleaning** and **Data Preprocessing** stages of the data science lifecycle using Python and Pandas.

## 📂 Repository Structure
- `notebook.ipynb`: The main Jupyter Notebook containing the Python code for data cleaning and transformation.
- `bank_marketing.csv`: The raw dataset before processing.
- `client.csv`: Cleaned data focusing on client information (age, job, marital status, etc.).
- `campaign.csv`: Cleaned data regarding the marketing interactions (duration, contact type, outcome).
- `economics.csv`: Cleaned data featuring economic indicators (interest rates, CPI, etc.).

## 🛠️ Technologies Used
- **Python**
- **Pandas** for data manipulation and cleaning.
- **Data Lab** for interactive development.

## 🧹 Data Cleaning Steps
The following tasks were performed during the cleaning process:
1. **Handling Missing Values:** Identifying and managing null or "unknown" entries.
2. **Standardizing Formats:** Ensuring consistency in categorical data (e.g., converting "dot" separators to "underscore").
3. **Date Conversion:** Formatting month and day information into standard date formats.
4. **Data Normalization:** Splitting the large raw dataset into three distinct, logical tables to reduce redundancy.
5. **Boolean Mapping:** Converting "yes"/"no" success indicators into binary (1/0) values.

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/hyunito/cleaning-bank-marketing-campaign-data.git](https://github.com/hyunito/cleaning-bank-marketing-campaign-data.git)
