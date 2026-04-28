# Payment Fraud Analytics

## Project Overview
End-to-end data analysis of 284,807 real credit card transactions to identify 
fraud patterns, peak fraud hours, and high-risk transaction amounts.
Built using Python for analysis and Tableau for interactive visualization.

## Business Problem
Credit card fraud costs financial institutions billions annually. This project 
analyzes transaction patterns to identify when, how much, and what type of 
transactions are most likely to be fraudulent.

## Dataset
- Source: Kaggle - Credit Card Fraud Detection (ULB Machine Learning Group)
- 284,807 transactions over 2 days
- 492 confirmed fraud cases (0.17% fraud rate)
- Features: Time, Amount, V1-V28 (anonymized via PCA), Class

## Tools Used
- Python (pandas, numpy, matplotlib, seaborn)
- Jupyter Notebook
- Tableau Public

## Key Findings

### 1. Fraud Overview
- Total transactions: 284,807
- Fraud transactions: 492 (0.1727%)
- Total fraud amount: $60,127.97
- Average fraud transaction: $122.21 vs $88.29 legitimate

### 2. Peak Fraud Hours
- Fraud peaks at 2am (57 cases) and 11am (53 cases)
- Night wave: cardholders asleep, minimal monitoring
- Business hours wave: online fraud during shopping hours
- Recommendation: Maximum alert intensity at 2am and 11am

### 3. Card Testing Behavior
- 27 transactions with $0 amount detected
- Criminals verify stolen cards with $0 before real purchases
- Recommendation: Flag $0 authorization followed by transaction above $100

### 4. Amount Patterns
- Secondary fraud spike at $90-$100 suggests threshold avoidance
- Fraud rate increases with amount:
  - Under $50: 0.147% fraud rate
  - $50-100: 0.150% fraud rate
  - $100-200: 0.163% fraud rate
  - $200-500: 0.254% fraud rate
  - Above $500: 0.408% fraud rate (nearly 3x baseline)
- Recommendation: Enhanced verification for transactions above $200

### 5. Combined High Risk Profile
Highest risk transactions are above $200 occurring between 2am-3am 
or 10am-12pm. These combined risk factors should trigger enhanced verification.

## Dashboard
View interactive Tableau dashboard here:
[Payment Fraud Analytics Dashboard](YOUR_TABLEAU_URL_HERE)

## Files
- 01_fraud_eda.ipynb - Main analysis notebook
- fraud_tableau.csv - Clean exported dataset
- charts/ - All visualization images

## Background
Analysis informed by 3 years experience at Visa working with payment 
transaction data, API validation, and fraud monitoring systems.

## Author
- LinkedIn: YOUR_LINKEDIN_URL
- Tableau: YOUR_TABLEAU_URL
