# Real-Estate-Market-Analysis
Real Estate Market Analysis (2025) is a project where I explored the King County housing dataset to see what drives house prices and built regression models (Random Forest hit ~0.89 R²) to predict them.
# Real Estate Market Analysis (2025)

This Real Estate Market Analysis (2025) project looks at housing trends and price behaviour using the King County Housing Dataset (Kaggle). I focus on what actually affects house prices, how the market behaves across regions, and I build regression models to predict property prices.

---

## 🎯 Project Goals

- Find the key features that influence house prices  
- Explore and visualise patterns in the real estate market  
- Build regression models to predict house prices  
- Give practical insights for buyers, investors, and agents  
- Simulate price trends up to 2025 for a more recent view  

---

## 🧠 Skills & Concepts

- Data cleaning and preprocessing  
- Exploratory Data Analysis (EDA)  
- Feature engineering  
- Data visualisation (Matplotlib, Seaborn)  
- Machine learning (regression models)  
- Model evaluation: R², RMSE, MAE  

---

## 🗂️ Dataset

- **Source:** Kaggle – King County House Sales Dataset  
- **Rows:** 21,613  
- **Columns:** 21  

**Main columns used:**

- `price` – target variable (house sale price)  
- `bedrooms`, `bathrooms`, `sqft_living`, `floors` – basic property features  
- `waterfront`, `view`, `condition`, `grade` – quality indicators  
- `zipcode`, `lat`, `long` – location details  
- `yr_built`, `yr_renovated` – construction and renovation years  

---

## 🔍 Main Insights

From the analysis:

- `sqft_living` (living area) has the strongest link with price  
- Waterfront homes sell for a clear premium  
- Newer homes (especially after 2010) tend to show higher price growth  
- Some zip codes (for example, **98053** and **98103**) are regularly among the most expensive  
- High-grade and well-maintained properties attract the most buyer interest  

---

## 📊 Visualisations

All plots are saved in the `visuals/` folder.

| File                         | Description                                      |
|------------------------------|--------------------------------------------------|
| `price_distribution.png`     | Overall price distribution                       |
| `price_vs_sqft.png`          | Price vs. living area                            |
| `correlation_heatmap.png`    | Correlation between numeric features             |
| `feature_importance.png`     | Most important features for prediction           |
| `price_trend_by_year.png`    | Average price trend by year (up to 2025)         |
| `zipcode_price_map.png`      | Average price by region/zipcode                  |

---

## 🤖 Models & Results

I tested multiple regression models and compared their performance.

**Model performance:**

| Model                   | R² Score | MAE       | RMSE      |
|-------------------------|---------:|----------:|----------:|
| Linear Regression       | 0.70     | 120,000   | 180,000   |
| Random Forest Regressor | 0.89     | 45,000    | 85,000    |

The **Random Forest Regressor** performed the best, with around **0.89 R²**, and is the main model used for price prediction in this project.

---

## ⚙️ Tech Stack

- **Language:** Python 3  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  
- **Environment:** Google Colab / Jupyter Notebook  

---

## 📁 Folder Structure

```text
Real_Estate_Market_Analysis_2025/
├── Real_Estate_Investment_Analysis_(2025).ipynb   # Main notebook
├── kc_house_data.csv                              # Dataset
├── visuals/                                       # Exported plots
│   ├── price_distribution.png
│   ├── price_vs_sqft.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   ├── price_trend_by_year.png
│   └── zipcode_price_map.png
└── README.md                                      # Project docs

