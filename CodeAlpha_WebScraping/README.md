# 🕷️ Project Title

**Web Scraping: E-Commerce Product Analysis**
CodeAlpha Data Analytics Internship · Task 1

## 📌 Project Overview

A Python web scraper that collects product data from a public e-commerce sandbox site and turns it into a clean, analysis-ready CSV dataset.

## ❓ Problem Statement

Product information on websites is spread across many pages and is slow to collect by hand. This project automates the collection.

## 🎯 Objectives

- Extract data from web pages using Python.
- Handle HTML structure and pagination.
- Build a custom dataset for product analysis.

## 📂 Dataset Description

The scraper saves one row per book to `products.csv`.

| Field | Description |
|---|---|
| 📖 `title` | Product name |
| 💰 `price` | Price in £ |
| ⭐ `rating` | Star rating, 1 to 5 |
| ✅ `in_stock` | Availability (True/False) |
| 🗂️ `category` | Product category |
| 🔢 `upc` | Unique product code |
| 💬 `num_reviews` | Number of reviews |
| 📦 `stock_count` | Units available |
| 🔗 `url` | Product page link |

## 📥 Data Collection

The data comes from **[books.toscrape.com](https://books.toscrape.com)**, a public sandbox built for practising web scraping.

- 🔄 **Pagination:** follows the “next” button through every page
- 🔍 **Two-level scraping:** reads listing pages and individual product pages
- 🔁 **Retry logic:** retries failed requests up to 3 times
- ⏱️ **Polite scraping:** waits 1 second between requests

## 🧹 Data Cleaning and Preprocessing

- Removes duplicates.
- Fixes text encoding.
- Converts prices and ratings to numbers.

## 📈 Results and Findings

The scraper produces `products.csv`, a structured dataset ready for analysis.

## ✅ Conclusion

The project automates product data collection across multiple pages and prepares a clean dataset for further analysis.

## 🚀 Future Improvements

- Add visualizations and a full EDA notebook.
- Store data in a SQLite database.
- Speed up scraping with concurrent requests, while respecting site limits.
- Extend the scraper to other sites that permit scraping.

## 🛠️ Technologies and Libraries Used

| Tool | Purpose |
|---|---|
| 🐍 Python 3 | Core language |
| 🌍 Requests | Fetching web pages |
| 🍜 BeautifulSoup4 | Parsing HTML |
| 🐼 Pandas | Cleaning data and saving the CSV |

## 🗂️ Project Folder Structure

```text
CodeAlpha_WebScraping/
├── scrape_products.py   # Main scraper script
├── products.csv         # Generated dataset
└── README.md            # Project documentation
```

## 💻 Installation and Setup

```bash
git clone https://github.com/sanikadshinde264/CodeAlpha_DataAnalytics.git
cd CodeAlpha_DataAnalytics/CodeAlpha_WebScraping
pip install requests beautifulsoup4 pandas
```

## ▶️ How to Run the Project

```bash
python scrape_products.py
```

The scraper creates `products.csv` in the same folder.

> 💡 **Tip:** For a quick test, set `MAX_PAGES = 2` in the script. For a faster full run, set `SCRAPE_DETAILS = False`.

## 👩‍💻 Author

**Sanika Deepak Shinde**
Data Analytics Intern, CodeAlpha

---

## 🔗 Connect With Me

* 📧 **Email:** [sanikadeepakshinde@gmail.com](mailto:sanikadeepakshinde@gmail.com)
* 💼 **LinkedIn:** [linkedin.com/in/sanikadshinde264](https://linkedin.com/in/sanikadshinde264)
* 🐙 **GitHub:** [github.com/sanikadshinde264](https://github.com/sanikadshinde264)

---

⭐ Thank you for visiting my repository!
