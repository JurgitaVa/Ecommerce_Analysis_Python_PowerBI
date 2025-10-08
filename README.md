# E-commerce Sales Analysis (Python)

This project analyzes two months of e-commerce data to uncover what drives sales and customer loyalty.

The analysis includes **data cleaning, exploratory analysis, RFM segmentation, association rules (Apriori)**, and **visual insights** created in Python.

---

## Goal
To understand:
- Which products and categories drive the highest revenue  
- What patterns exist in customer behavior  
- How to identify loyal and at-risk customer segments  
- What product combinations are frequently purchased together  

---

## Project Workflow
1️⃣ **Data Cleaning** – remove duplicates, fix missing values, unify formats  
2️⃣ **Exploratory Analysis** – sales by day, hour, product, category  
3️⃣ **RFM Segmentation** – identify customer value and loyalty  
4️⃣ **Association Rules (Apriori)** – discover product relationships  
5️⃣ **Insights & Visuals** – interpret results with graphs and heatmaps  

---

## Project Structure
```
notebooks/
 └── baigiamasis.ipynb
data/
 ├── raw/
 └── processed/
reports/
 └── summary_lt.pdf
```

--- 

## Key Findings
- Certain product categories dominate revenue
- RFM segmentation revealed several loyal and at-risk groups
- Association rules uncovered strong cross-sell patterns
- Clear seasonality and daily purchasing trends

---

## Tech Stack
Python (Pandas, NumPy, Seaborn, Matplotlib, Scikit-learn, Mlxtend, Datetime)

---

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook baigiamasis.ipynb
```



## Author
Jurgita Varanauskaitė  
📧 [jurgita.varanauskaite@gmail.com](mailto:jurgita.varanauskaite@gmail.com)
