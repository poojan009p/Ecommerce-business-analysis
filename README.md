🧰 Tools Used
Python
Pandas, NumPy
Matplotlib, Seaborn
Jupyter Notebook

📊 Dataset Overview
Order-level sales data
Product, category, quantity, price, cost, discount

🔄 Workflow
1. Data Cleaning
Handled missing values in Product, Category, and Discount columns
Standardized product names (case normalization, whitespace removal)
2. Feature Engineering

Created business metrics:

Sales = Quantity × Unit Price
Net Sales = Sales − Discount
Profit = Net Sales − Cost
Profit Margin = Profit / Net Sales × 100

📈 Key Insights
Tablets have the lowest profit margin due to high discount rates
Certain orders generate negative profit (loss-making transactions)
Discount strategy is directly impacting profitability

💡 Business Recommendations
Reduce excessive discounts on Tablet category
Review pricing strategy for low-margin products
Focus on improving profitability rather than only increasing sales

📌 Key Learnings
Transformed raw data into business KPIs
Understood how discounts impact profit
Practiced end-to-end data analysis workflow
