# 🛒 Project Title

**CodeAlpha E-Commerce Exploratory Data Analysis (EDA)**

## 📌 Project Overview

An exploratory analysis of an e-commerce sales and customer dataset, completed as part of the **CodeAlpha Data Analytics Internship (Task 2)**.

## ❓ Problem Statement

An e-commerce business needs to understand its sales trends, product categories, customer behavior and returns in order to make better decisions.

## 🎯 Objectives

- Assess the quality of the data.
- Study sales trends and seasonality.
- Compare product categories.
- Analyze customer demographics, loyalty, returns and churn.
- Test relationships between variables.

## 📂 Dataset Description

| Detail | Value |
|---|---|
| File | `ecommerce_customer_data_custom_ratios.csv` |
| Purchases | 250,000 |
| Customers | 49,673 |
| Date Range | January 2020 – September 2023 |

**Features:** Customer ID, Purchase Date, Product Category, Product Price, Quantity, Total Purchase Amount, Payment Method, Customer Age, Returns, Customer Name, Age, Gender, Churn

## 📥 Data Collection

The dataset was obtained from **Kaggle**. The CSV file is not included in this repository.

## 🧹 Data Cleaning and Preprocessing

- Checked data types, missing values and duplicate rows.
- Found `Returns` missing in about 19% of rows. These records are excluded from return-rate calculations.
- Identified `Age` as a duplicate of `Customer Age`.
- Found that `Total Purchase Amount` never equals `Product Price × Quantity`, so the recorded total is used as revenue.
- Checked outliers with the IQR method and boxplots. None were detected.

## 📊 Exploratory Data Analysis (EDA)

- Monthly, quarterly and yearly sales trends
- Revenue, units sold, average order value and return rate by category
- Revenue and units sold by price band
- Spending by age and gender
- Repeat purchases, top customers, churn, purchase timing and payment patterns
- Correlation analysis and hypothesis testing

### Visualizations

| Visualization | Link |
|---|---|
| Monthly Revenue Trend | [View Chart](figures/03_monthly_sales_trend.png) |
| Category Analysis | [View Chart](figures/07_category_analysis.png) |
| Age & Gender Spending | [View Chart](figures/09_age_gender_spending.png) |
| Correlation Heatmap | [View Chart](figures/13_correlation_heatmap.png) |

## ⚙️ Feature Engineering

The data was grouped into time periods (month, quarter, year), price bands and age groups for analysis.


## 📈 Results and Findings

- **Revenue:** about 681 million in recorded purchase value.
- **Trends:** quarterly revenue is stable at around 45–47 million with no strong seasonality. Q3 2023 is lower because the data ends on 15 September 2023.
- **Categories:** Books and Clothing contribute about 30% each, Electronics and Home about 20% each. Average order value ranges from 2,714 to 2,736.
- **Age:** average order value rises from 2,616 (18–24) to 2,845 (65–70), but the correlation with revenue is weak (0.05).
- **Gender:** no significant difference in order value (p = 0.47).
- **Loyalty:** 96.6% of customers bought more than once, about 5 purchases on average. The top 20% generated 35% of revenue.
- **Returns:** about 50% of purchases with a known status were returned, with similar rates across categories.
- **Churn:** about 20%. Churned and active customers spend at similar levels.

**Limitations:** there are no product names, order IDs or cost column, so profit could not be calculated. The data appears to be synthetic.

## ✅ Conclusion

Sales are stable across time and categories, and most customers buy repeatedly. The high return rate is the main concern, so return reasons, product quality and customer feedback should be investigated first.

## 🚀 Future Improvements

- Build a customer churn prediction model.
- Segment customers using RFM analysis and clustering.
- Create an interactive dashboard in Power BI or Streamlit.
- Validate the findings on real business data.

## 🛠️ Technologies and Libraries Used

Python • Pandas • NumPy • Matplotlib • Seaborn • SciPy

## 🗂️ Project Folder Structure

```text
CodeAlpha_E-Commerce_Exploratory_Data_Analysis/
├── data/                 # place the Kaggle CSV here
├── figures/              # generated charts
├── eda_ecommerce.py
├── requirements.txt
└── README.md
```

## 💻 Installation and Setup

```bash
git clone https://github.com/sanikadshinde264/CodeAlpha_DataAnalytics.git
cd CodeAlpha_DataAnalytics/CodeAlpha_E-Commerce_Exploratory_Data_Analysis
pip install -r requirements.txt
```

Download the dataset from Kaggle and place it in the `data/` folder.

## ▶️ How to Run the Project

```bash
python eda_ecommerce.py
```

Charts are saved in `figures/`, and cleaned data is saved as `cleaned_ecommerce_data.csv`.

## 👩‍💻 Author

**Sanika Deepak Shinde**
Data Analytics | Python | SQL | Power BI

---

## 🔗 Connect With Me

* 📧 **Email:** [sanikadeepakshinde@gmail.com](mailto:sanikadeepakshinde@gmail.com)
* 💼 **LinkedIn:** [linkedin.com/in/sanikadshinde264](https://linkedin.com/in/sanikadshinde264)
* 🐙 **GitHub:** [github.com/sanikadshinde264](https://github.com/sanikadshinde264)

---

⭐ Thank you for visiting my repository!
