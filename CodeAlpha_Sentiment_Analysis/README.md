# 💬 Project Title

**Sentiment Analysis: Amazon Fine Food Reviews**
CodeAlpha Data Analytics Internship · Task 4

## 📌 Project Overview

A Python project that classifies customer reviews as positive, negative or neutral, detects the emotions behind them and turns the results into business insights.

![Sentiment Dashboard](sentiment_outputs/sentiment_dashboard.png)

## ❓ Problem Statement

Businesses receive too many reviews to read one by one, so they need an automated way to understand customer opinion.

## 🎯 Objectives

- Classify reviews by sentiment.
- Detect the emotions expressed in them.
- Find keywords linked to positive and negative reviews.
- Track sentiment over time.
- Support marketing and product decisions.

## 📂 Dataset Description

**Amazon Fine Food Reviews** contains 568,454 reviews. A random sample of **20,000** was analyzed.

| Column Used | Purpose |
|---|---|
| `Text` | Review text analyzed for sentiment and emotion |
| `Score` | Star rating (1 to 5), used to check the results |
| `Time` | Review date (Unix timestamp), used for the trend chart |

## 📥 Data Collection

The dataset was obtained from [Kaggle](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews). The full file (about 300 MB) is not included in this repository.

## 🧹 Data Cleaning and Preprocessing

- Took a random sample of 20,000 reviews.
- Cleaned and prepared the review text for analysis.

## 📊 Exploratory Data Analysis (EDA)

- Distribution of positive, neutral and negative reviews
- Comparison of text sentiment with star ratings
- Keyword analysis of positive and negative reviews
- Emotion distribution and sentiment trend over time

## ⚙️ Feature Engineering

Each review is given a sentiment score (-1 to +1), a sentiment label and emotion measures. Scikit-learn is used to extract keywords.

## 📏 Model Evaluation

Text sentiment was compared with star ratings and matched **80%** of the time.

## 📈 Results and Findings

- **Sentiment:** 88.3% positive, 2.1% neutral, 9.6% negative
- **Negative keywords:** bad, disappointed, awful, problem, money
- **Positive keywords:** great, good, love, best, delicious
- **Strongest emotions:** trust (23%), joy (22%), anticipation (19%)
- **Trend:** stable, with the positive share moving only 0.6 points between the two halves of the period

Read the [full write-up](KEY_FINDINGS.md) or the [auto-generated insights](sentiment_outputs/key_insights.md).

**Recommendations**

- Check packaging, shipping, order problems and price against value for poorly reviewed products.
- Use praised themes (delicious, perfect, sweet) in marketing.
- Respond quickly to negative reviews.
- Re-run the analysis regularly.

**Limitations**

- Lexicon-based tools can miss sarcasm, slang and context.
- Some keywords reflect the product type, such as “trap” for pest traps.
- Results come from a sample, and the tools work best on English text.

## ✅ Conclusion

Most sampled reviews are positive and sentiment stayed stable over time. The negative reviews point to areas where products and service can improve.

## 🚀 Future Improvements

- Compare with Naive Bayes or a transformer model.
- Analyze social media or news data.
- Break results down by product category.
- Build an interactive web dashboard.

## 🛠️ Technologies and Libraries Used

Python 3 • Pandas • NumPy • VADER • NRCLex • Scikit-learn • Matplotlib • Seaborn

## 🗂️ Project Folder Structure

```text
CodeAlpha_Sentiment_Analysis/
├── sentiment_analysis.py
├── sentiment_outputs/
│   ├── sentiment_dashboard.png
│   ├── scored_data.csv
│   └── key_insights.md
├── KEY_FINDINGS.md
└── README.md
```

## 💻 Installation and Setup

```bash
git clone https://github.com/sanikadshinde264/CodeAlpha_DataAnalytics.git
cd CodeAlpha_DataAnalytics/CodeAlpha_Sentiment_Analysis
pip install pandas numpy matplotlib seaborn scikit-learn vaderSentiment nrclex
python -m textblob.download_corpora
```

Download `Reviews.csv` from Kaggle and place it in this folder.

## ▶️ How to Run the Project

```bash
python sentiment_analysis.py
```

Open `sentiment_outputs/` to view the results. To use another dataset, edit the `COLS` block at the top of the script.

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
