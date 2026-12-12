# 📈 Website Performance Analysis

Exploratory data analysis (EDA) of hourly website traffic exported from **Google Analytics 4 (GA4)**. The project cleans the raw export, validates it, and visualises traffic volume, engagement quality, and peak-hour behaviour across marketing channels.

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Tools & Libraries](#-tools--libraries)
- [Data Cleaning & Validation](#-data-cleaning--validation)
- [Analysis & Visualisations](#-analysis--visualisations)
- [Key Insights](#-key-insights)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)

---

## 🎯 Project Overview
The goal is to understand **how visitors reach the website and how engaged they are**, by answering:

- How do sessions and users change over time?
- Which channels bring the most users?
- Which channels hold visitors' attention the longest?
- How consistent is the engagement rate within each channel?
- What share of sessions are engaged vs non-engaged?
- At which hours of the day is traffic highest?

## 🗂 Dataset
| Item | Details |
|---|---|
| Source | Google Analytics 4 data export (CSV) |
| Granularity | Hourly, by channel group |
| Rows | 3,181 |
| Period | 6 Apr 2024 – 3 May 2024 |
| Channels | Organic Social, Direct, Organic Search, Referral, Unassigned, Organic Video, Email |

**Columns:** `channel group`, `DateHour`, `Users`, `Sessions`, `Engaged Sessions`, `Average engagement time per session`, `Engaged sessions per user`, `Events per session`, `Engagement rate`, `Event count`

## 🛠 Tools & Libraries
Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## 🧹 Data Cleaning & Validation
1. Promoted the first data row to the header (GA export had a metadata row) and renamed all columns.
2. Converted `DateHour` (format `YYYYMMDDHH`) to a proper `datetime`.
3. Converted all metric columns from text to numeric types (`errors="coerce"`).
4. Created an `Hour` feature (0–23) for hour-of-day analysis.
5. Validated with `df.info()` – no null values across 3,181 rows – and `df.describe()`.

## 📊 Analysis & Visualisations

### 1. Sessions and Users Over Time
![Sessions and Users Over Time](images/01_sessions_users_over_time.png)

### 2. Total Users by Channel
![Total Users by Channel](images/02_total_users_by_channel.png)

### 3. Average Engagement Time by Channel
![Average Engagement Time by Channel](images/03_avg_engagement_time_by_channel.png)

### 4. Engagement Rate Distribution by Channel
![Engagement Rate Distribution](images/04_engagement_rate_distribution.png)

### 5. Engaged vs Non-Engaged Sessions
![Engaged vs Non-Engaged Sessions](images/05_engaged_vs_non_engaged_sessions.png)

### 6. Traffic by Hour and Channel
![Traffic by Hour and Channel](images/06_traffic_by_hour_and_channel.png)

### 7. Engagement Rate vs Sessions Over Time
![Engagement Rate vs Sessions](images/07_engagement_rate_vs_sessions.png)

## 💡 Key Insights
- **Organic Social is the biggest traffic driver**, bringing clearly more users than Direct, Organic Search, and Referral, which are similar to each other.
- **Email, Organic Video, and Unassigned contribute very little traffic.**
- **Referral visitors are the most engaged among the major channels**: longer average engagement time and about twice as many engaged as non-engaged sessions.
- **Direct is the only major channel where non-engaged sessions outnumber engaged ones.**
- **Organic Video shows the highest average engagement time, but on very few sessions**, so the result is volatile (wide error bars) and should be treated with caution.
- **Traffic peaks late in the evening and around midnight**, especially for Organic Social, and is lowest in the early morning hours.
- Overall mean engagement rate is about **50%** and average session volume is about **51 sessions per hour-channel row**.
- `Average engagement time per session` has extreme outliers (max ≈ 4,525 seconds), so the median (~49 s) is more representative than the mean (~67 s).

## 📁 Project Structure
```
Website-Performance-Analysis/
│── Website_Performance_Analysis_Project.ipynb
│── README.md
└── images/
    ├── 01_sessions_users_over_time.png
    ├── 02_total_users_by_channel.png
    ├── 03_avg_engagement_time_by_channel.png
    ├── 04_engagement_rate_distribution.png
    ├── 05_engaged_vs_non_engaged_sessions.png
    ├── 06_traffic_by_hour_and_channel.png
    └── 07_engagement_rate_vs_sessions.png
```

## ▶️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Website-Performance-Analysis.git
   cd Website-Performance-Analysis
   ```
2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```
3. Place your GA4 export CSV in the project folder and update the path in the first data-loading cell (the notebook currently reads from a local `C:/Users/USER/Downloads/...` path).
4. Open and run the notebook:
   ```bash
   jupyter notebook Website_Performance_Analysis_Project.ipynb
   ```

## 🔮 Future Improvements
- Add day-of-week and weekday vs weekend analysis
- Handle outliers in engagement time
- Build an interactive dashboard (Power BI / Tableau / Plotly)
- Add statistical tests to compare channel engagement

---
⭐ If you found this project useful, consider giving it a star!
