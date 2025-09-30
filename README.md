# 🛒 Retail Theft & Shrinkage Forecasting

## 📌 Problem Statement
Retailers lose billions annually to shrinkage (theft, fraud, inventory loss).  
**Business Question:**  
- How much revenue will we lose to theft this month?  
- Which products are most at risk?  

## 📊 Data
- Kaggle Retail Demand Forecasting dataset ([link](https://www.kaggle.com/competitions/demand-forecasting-kernels-only))  
- Kaggle Instacart Basket dataset ([link](https://www.kaggle.com/c/instacart-market-basket-analysis))  
- Simulated theft events injected into product-level sales data  

## 🛠️ Methodology
1. **Data Processing:** Aggregated transactions into weekly sales by product/category.  
2. **Exploratory Analysis:** Identified categories with high variance → potential theft.  
3. **Forecasting:** Built ARIMA/Prophet models to predict shrinkage volume.  
4. **Classification:** Applied XGBoost to identify “at-risk” products.  

## 📈 Results
- Forecasted ~$45K monthly shrinkage.  
- Top 10 high-risk products = cosmetics & alcohol (~72% of losses).  

## 💡 Business Impact
- Targeted inventory/security efforts reduce projected losses by ~20%.  
- ROI: $8K/month saved in security costs.  

## 📂 Deliverables
- Jupyter notebook with models.  
- Streamlit dashboard: shrinkage forecast + top stolen products.  
- [Slide deck PDF](link) for stakeholders.  
