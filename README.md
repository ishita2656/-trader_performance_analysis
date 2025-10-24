
# Trader Performance Analysis  
**Candidate:** Ishita Nath  

## 📂 Project Overview
This project analyzes trader performance by merging **trades** and **sentiment** datasets. The workflow includes data cleaning, feature engineering, exploratory data analysis (EDA), and visualization of trading patterns and PnL performance.  

**Key objectives:**  
- Merge trades with nearest sentiment timestamps.  
- Calculate trade metrics such as trade value, PnL, and leverage-adjusted PnL ratio.  
- Analyze trade activity over time and sentiment impact.  
- Generate visualizations for insights and reporting.

---

## 🗂 Folder Structure
ds_Ishita_Nath/
├── notebook_1.ipynb # Main Colab notebook with full analysis
├── csv_files/ # Cleaned and intermediate datasets
│ └── merged_clean.csv
├── outputs/ # Visualizations
│ ├── pnl_vs_sentiment.png
│ ├── trades_per_hour.png
│ ├── trades_per_weekday.png
│ ├── correlation_matrix.png
│ ├── pnl_by_cluster.png (if clusters exist)
│ └── corr_numeric_features.png
├── ds_report.pdf # Final summarized report
└── README.md # Project description & instructions


---

## 📈 How to Use
1. Open the notebook(s) in **Google Colab**: https://colab.research.google.com/drive/1vrd0KMKMcPyXRknnH8vw6EvQemL5NJpw?usp=sharing   
2. All preprocessing, EDA, feature engineering, and visualization steps are included.  
3. Plots and CSV files are saved in their respective folders for easy reference.  
4. The PDF report (`ds_report.pdf`) contains all analysis summaries and key insights.  

---

## ⚡ Notes
- All code cells in notebooks are designed to run **end-to-end without errors**.  
- Missing values and non-numeric entries have been handled during preprocessing.  
- Trade clusters (if generated) are included for additional analysis.  
- Visual outputs are saved in high-resolution (`.png`) for submission.  

---

## 📄 Key Insights
- PnL ratio is mostly near zero across sentiments, with minor increases during extreme Greed.  
- Most trades occur during specific hours and mid-week days.  
- Trade value is moderately correlated with PnL.  
- Clustering helps segment trades into small, medium, and large categories for further analysis.

---

## 📝 Author
**Ishita Nath**  
Email: nathishita3@gmail.com  
Phone: +91-9579369425
