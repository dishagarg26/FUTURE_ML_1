# 📊 Sales Analytics & Forecasting Report  

This project demonstrates **Sales Analytics & Forecasting** using the popular **Superstore dataset**.  
It includes **data cleaning, forecasting, visualization, and automated report generation**.  

---

## 🔑 Key Features  
✔ Sales trend line with **Actual vs Forecasted data (Prophet)**  
✔ **Monthly & Yearly** sales comparisons  
✔ **Top-selling items** analysis  
✔ **Low & high seasons** detection  
✔ Auto-generated **PDF Report with plots & insights**  
✔ Ready-to-run on **Google Colab**  

---

## 📂 Project Workflow  
1. **Data Preparation**  
   - Clean and preprocess dataset (date formatting, grouping, etc.)  
   - Aggregate monthly/yearly sales  

2. **Time Series Forecasting**  
   - Implemented with **Facebook Prophet**  
   - 12-month forward sales forecast  

3. **Visualization**  
   - Actual vs Forecasted Sales trend  
   - Monthly & Yearly comparisons  
   - Top-selling products  
   - Low & High seasons  

4. **Report Generation**  
   - Export all plots + insights into a **PDF file**  
   - Includes automated commentary on trends  

---

## 🛠️ Tech Stack  
- **Python** (Pandas, Matplotlib, Seaborn, NumPy)  
- **Prophet** (time series forecasting)  
- **ReportLab** (PDF report generation)  

---

## 🚀 How to Run  

### ▶ On Google Colab  
1. Upload the `superstore-dataset-final.csv` dataset.  
2. Run the provided notebook code.  
3. The script will generate:  
   - `trend_forecast.png`  
   - `monthly_comparison.png`  
   - `yearly_comparison.png`  
   - `top_items.png`  
   - `low_seasons.png`  
   - **`Sales_Analytics_Report.pdf` (final report)**  


# Run the script
python sales_analytics.py
