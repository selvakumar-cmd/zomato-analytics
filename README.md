# 🍽️ Zomato Tamil Nadu Restaurant Analytics

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?style=for-the-badge&logo=pandas)
![Streamlit](https://img.shields.io/badge/Streamlit-Live%20Dashboard-FF4B4B?style=for-the-badge&logo=streamlit)
![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Charts-3F4F75?style=for-the-badge&logo=plotly)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 🚀 Live Demo

> **👉 [Click here to view the Live Interactive Dashboard](https://zomato-analytics-selvakumar.streamlit.app/)**

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://zomato-analytics-selvakumar.streamlit.app/)

---

## 📌 Project Overview

A comprehensive **Exploratory Data Analysis (EDA)** of **1,260 restaurants** across **12 major Tamil Nadu cities** (Chennai, Coimbatore, Madurai, Trichy, Salem, Tiruppur, Vellore, Thanjavur, Tirunelveli, Tuticorin, Kanyakumari, and Erode) using Zomato-style restaurant data. This project uncovers regional patterns in Tamil Nadu's food & dining market through interactive visualizations and statistical analysis.

> **Business Problem**: Help new restaurant owners and food startups in Tamil Nadu make data-driven decisions on city selection, cuisine mix, pricing tier, and online delivery strategy.

---

## 🎯 Key Business Insights

| # | Insight | Impact |
|---|---------|--------|
| 1 | **Chennai leads** with 300 restaurants | Highest market competition in TN |
| 2 | **Kanyakumari (3.81★) & Thanjavur (3.80★)** top ratings | Strong quality perception in Tier-2/3 cities |
| 3 | **64.6% restaurants** offer online ordering | 35.4% still missing delivery reach |
| 4 | **Fine Dining** averages 4.32★ vs 3.65★ for others | +0.67★ higher customer rating |
| 5 | **Affordable (44.9%) + Budget (22.6%)** lead volume | 67.5% of outlets serve value dining |
| 6 | **North Indian, Bakery, Chinese & Chettinad** lead | Core menu drivers across all 12 TN cities |

---

## 📊 Dashboard Preview

### Overview Dashboard
![Overview](charts/01_overview_dashboard.png)

### Top Cuisines Analysis
![Cuisines](charts/02_top_cuisines.png)

### Price vs Rating Analysis
![Price Rating](charts/03_price_vs_rating.png)

### City-wise Rating
![City Rating](charts/04_city_avg_rating.png)

### Online vs Offline
![Online](charts/05_online_vs_offline.png)

### Price Category
![Price](charts/06_price_category.png)

### Best Value Restaurants
![Value](charts/07_top_value_restaurants.png)

### Correlation Heatmap
![Heatmap](charts/08_correlation_heatmap.png)

---

## 🛠️ Tech Stack

```
Language   : Python 3.8+
Libraries  : Pandas, NumPy, Matplotlib, Seaborn, Plotly
Dashboard  : Streamlit (Live Web App)
IDE        : Jupyter Notebook / VS Code
Deployment : Streamlit Community Cloud
```

---

## 📁 Project Structure

```
Zomato_Analytics_Project/
│
├── 📓 zomato_analysis.py       ← Main EDA script
├── 🌐 app.py                   ← Streamlit Interactive Dashboard
├── 🗄️ zomato_sql_analysis.sql  ← SQL Business Queries
├── 📄 README.md                ← Project documentation
├── 📄 requirements.txt         ← Python dependencies
│
├── 📁 dataset/
│   ├── zomato_raw.csv          ← Raw dataset (1,260 records)
│   └── zomato_cleaned.csv      ← Cleaned & feature-engineered data
│
└── 📁 charts/
    ├── 01_overview_dashboard.png
    ├── 02_top_cuisines.png
    ├── 03_price_vs_rating.png
    ├── 04_city_avg_rating.png
    ├── 05_online_vs_offline.png
    ├── 06_price_category.png
    ├── 07_top_value_restaurants.png
    └── 08_correlation_heatmap.png
```

---

## ⚙️ How to Run Locally

### Step 1: Clone the Repository
```bash
git clone https://github.com/selvakumar-cmd/zomato-analytics.git
cd Zomato_Analytics_Project
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Run the Analysis Script
```bash
python zomato_analysis.py
```

### Step 4: Launch the Interactive Dashboard
```bash
streamlit run app.py
```
Then open your browser at `http://localhost:8501` 🚀

---

## 📈 Analysis Performed

- ✅ **Data Cleaning** — Missing value treatment, duplicate removal, type conversion
- ✅ **Feature Engineering** — Value Score, Price Category columns added
- ✅ **City-wise Analysis** — Restaurant count, avg rating per city
- ✅ **Cuisine Popularity** — Top cuisines across Tamil Nadu (including Chettinad, Biryani, South Indian)
- ✅ **Price vs Rating** — Bubble chart with vote popularity
- ✅ **Online Order Impact** — Rating & cost comparison
- ✅ **Price Category Analysis** — Budget to Luxury segmentation
- ✅ **Value-for-Money Ranking** — Custom scoring algorithm
- ✅ **Correlation Analysis** — Heatmap of numeric features
- ✅ **Business Recommendations** — Actionable insights for stakeholders

---

## 💼 Business Recommendations

1. **Expand into Tier-2 TN cities** (Madurai, Trichy, Salem) — lower competition with strong average ratings
2. **Offer multi-cuisine core menus** pairing regional favorites (Chettinad, South Indian, Biryani) with North Indian & Chinese
3. **Onboard the offline 35.4%** — enabling online ordering captures delivery demand across Tier-1 & Tier-2 markets
4. **Target the Affordable / Budget sweet spot** (`₹100–₹600` for two), which represents 67.5% of the Tamil Nadu market
5. **Invest in Fine Dining ambiance & table booking** — Fine Dining outlets average 4.32★ (+0.67★ above other formats)

---

## 🔗 Connect

- **Live App**: [https://zomato-analytics-selvakumar.streamlit.app/](https://zomato-analytics-selvakumar.streamlit.app/)
- **LinkedIn**: [https://www.linkedin.com/in/contact-selvakumar]


---

## 📜 License

This project is licensed under the MIT License.

---

⭐ **If this project helped you, please star the repository!**
