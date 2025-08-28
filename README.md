📌 Overview

This dataset contains retail transaction records for the year 2000. It can be used for tasks such as:

Market basket analysis

Customer purchase behavior analysis

Sales trend forecasting

Data mining and machine learning experiments

📂 File Information

File Name: Retail_Transactions_2000.csv

Format: CSV (comma-separated values)

Year Covered: 2000

📑 Columns Description

(From typical retail transaction datasets — adjust if different in your file)

TransactionID → Unique identifier for each transaction

CustomerID → Unique identifier for the customer (if available)

Date → Date of transaction

ProductID / Item → Identifier or name of the purchased product

Quantity → Number of units purchased

Price → Unit price of the item

TotalAmount → Total purchase value for the transaction

⚠️ If your dataset has different column names, replace the above with the actual headers. I can inspect and give the exact details if you want.

🔧 Usage

You can load the dataset in Python using pandas:

import pandas as pd

# Load dataset
df = pd.read_csv("Retail_Transactions_2000.csv")

# Preview data
print(df.head())


Example analysis:

Find most sold products

Calculate total sales by month

Perform customer segmentation

 Data Cleaning

Removed duplicate transactions
Standardized categorical values (m, MALE → Male)
Fixed invalid values (Quantity ≤ 0 or Price ≤ 0)

Feature Engineering
Derived TotalAmount if missing
Extracted Month and DayOfWeek from PurchaseDate
Created AgeGroup:
Under 18
18–30
31–40
41–50
50-60
Over 60

![alt text](5.png) 
![alt text](4.png) 
![alt text](3.png) 
![alt text](2.png) 
![alt text](1.png)
⚖️ License

Please verify the dataset’s license before public or commercial use.
If this is for personal/academic use, you can freely experiment.