# 🛍️ Diwali Retail Sales Analysis

A data analytics project that explores customer purchasing behavior during the Diwali holiday season. This analysis uncovers who the top buyers are, where they live, and what product categories generate the most revenue.

---

## 🚀 Key Insights Discovered

* **Core Customers**: **40.7%** of all orders come from young adults aged **26–35**, making them the primary target audience.
* **Gender Spend**: Unmarried female shoppers represent the single highest purchasing segment by total order count.
* **The Sales Paradox**: While **Clothing** gets the highest number of overall orders, the **Food** category brings in the most total money—accounting for **31.94%** of overall revenue.
* **Top Region**: The **Central Zone** (led heavily by **Uttar Pradesh**) is the top-performing geographic market.

---

## 🛠️ Data Cleaning & Fixes

* **Removed Empty Data**: Cleaned out completely blank columns (`Status` and `unnamed1`) to keep the dataset light.
* **Fixed Text Errors**: Repaired hidden encoding glitches in text fields (like fixing `Andhra\xa0Pradesh` to regular text).
* **Code Efficiency**: Avoided slow loops by using fast, built-in Pandas group logic to find exactly what repeating shoppers buy.

---

## 🧰 Tech Stack

* **Language**: Python
* **Data Handling**: Pandas, NumPy
* **Charts & Visuals**: Matplotlib, Seaborn

---

## 📁 Folder Structure

```text
├── Diwali Sales Data.csv    # The raw dataset
├── sales_analysis.ipynb     # Jupyter Notebook with code and charts
└── README.md                # Project documentation (this file)
```

---

## 🏃 How to Run This Project

1. Clone this repository to your computer:
   ```bash
   git clone https://github.com
   ```
2. Install the required tools:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Open `sales_analysis.ipynb` in VS Code or Jupyter Notebook and run the cells.
