# 📊 Bank Loan Analysis Report

This project performs an **Exploratory Data Analysis (EDA)** on bank loan data to uncover insights about loan applications, funded amounts, repayments, interest rates, and borrower profiles.  
The analysis uses **Python**, **Pandas**, **Seaborn**, **Matplotlib**, and **Plotly** to create both static and interactive visualizations.

---

## 📂 Project Structure
- **Bank_Loan.ipynb** — Main Jupyter Notebook with full analysis and visualizations.
- **financial_loan.xlsx** — Dataset containing loan records.
- **README.md** — Project documentation.

---

## 📈 Analysis Overview
The notebook covers:

### 1. Data Understanding
- Importing required libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`)
- Loading loan dataset from Excel
- Viewing metadata (rows, columns, data types)

### 2. Loan Performance Metrics
- **Total Loan Applications** (overall and month-to-date)
- **Total Funded Amount** (overall and month-to-date)
- **Total Amount Received** (overall and month-to-date)
- **Average Interest Rate**
- **Average Debt-to-Income Ratio (DTI)**

### 3. Loan Quality Segmentation
- **Good Loan Metrics** — loans that are paid on time / performing well
- **Bad Loan Metrics** — defaults, delays, and high-risk loans

### 4. Trend Analysis
- **Monthly Trends** by issue date for:
  - Total Funded Amount
  - Total Amount Received
  - Total Loan Applications

### 5. Regional & Demographic Analysis
- **State-wise Analysis** for funded amounts
- **Loan Term Analysis** (short-term vs. long-term)
- **Employment Length Impact** on funded amounts
- **Loan Purpose Analysis**
- **Home Ownership Impact** on funded amounts

---

## 📊 Dataset, Usage, Visualizations, Future Improvements, License & Contact

### Dataset
The dataset includes:
- **Loan Information** — amount, term, interest rate, funded amount
- **Borrower Demographics** — employment length, home ownership, state
- **Loan Performance** — repayment amounts, good/bad loan classification
- **Timeline Data** — issue dates for monthly trend analysis

### 📬 Contact
Email: chanchal01232@gmail.com

LinkedIn: https://www.linkedin.com/in/chanchalmahor/

### Usage
1. Clone the repository:
```bash
git clone https://github.com/chanchalmahor/Bank_Loan_Analysis_using_python
cd Bank_Loan_Analysis_using_python
