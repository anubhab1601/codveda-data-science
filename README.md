# Codveda Data Science Pipeline

A comprehensive data science project showcasing the complete workflow from **web scraping** through **machine learning** to **time series forecasting**. This project demonstrates proficiency in data collection, preprocessing, exploratory analysis, machine learning, and predictive modeling.

## 🎯 Project Overview

This project implements a 9-task data science pipeline across 3 difficulty levels:
- **Level 1**: Data collection, cleaning, and exploratory analysis
- **Level 2**: Machine learning (regression, classification, clustering)
- **Level 3**: Time series analysis and forecasting

Each task is available in both **Python script** and **Jupyter Notebook** formats for maximum flexibility.

## 📊 Tasks Breakdown

### Level 1: Data Fundamentals

| Task | Description | Input | Output |
|------|-------------|-------|--------|
| **Task 1: Web Scraping** | Scrape Ethiopian Airlines reviews from AirlineQuality.com | Web URL | 151+ reviews CSV |
| **Task 2: Data Cleaning** | Clean, preprocess, and feature engineer review data | Raw reviews | Processed dataset with 7 engineered features |
| **Task 3: EDA** | Exploratory data analysis with visualizations | Processed data | 5 exploratory plots + summary statistics |

**Output Files:**
- `ethopian_airways_reviews.csv` – Raw scraped reviews
- `clean_ethiopian_airlines_data.csv` – Cleaned dataset
- `processed_ethiopian_airlines_data.csv` – Preprocessed with features
- Boxplot, Histogram, Scatter, Heatmap, Summary PNG files

---

### Level 2: Machine Learning

| Task | Description | Technique | Performance |
|------|-------------|-----------|-------------|
| **Task 1: Regression** | Compare 3 regression models on housing price prediction | Linear, Decision Tree, Random Forest | RF R² = 0.876 |
| **Task 2: Classification** | Customer churn prediction with confusion matrices | Logistic Regression, Random Forest | Detailed classification reports |
| **Task 3: Clustering** | Segment customers using K-means with PCA projection | K-means, Elbow method, PCA | 5 optimal clusters identified |

**Output Files:**
- `level2_regression_results.csv` – Model comparison metrics
- `confusion_matrix_*.png` – Classification confusion matrices
- Elbow plot and cluster projection scatter plot
- `cluster_projection.csv` – Customer segments

---

### Level 3: Time Series

| Task | Description | Method | Key Metric |
|------|-------------|--------|-----------|
| **Task 1: Decomposition** | Decompose SBUX stock price into components | Seasonal decomposition | Trend, seasonality, residuals |
| **Task 2: Smoothing** | Apply smoothing techniques to price data | Moving average, Exponential smoothing | Noise reduction comparison |
| **Task 3: Forecasting** | Forecast future stock prices with confidence intervals | SARIMA(1,1,1)x(1,0,1,5) | RMSE = $4.42 |

**Output Files:**
- `level3_trend_seasonality_residuals.png` – Decomposition plot
- `level3_price_smoothing.png` – Smoothing comparison
- `level3_stock_price_forecast.png` – Forecast with confidence bands

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- pip or conda

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/codveda-data-science.git
   cd codveda-data-science
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Create output directories (auto-created by tasks):**
   ```bash
   mkdir -p data output
   ```

### Running Tasks

**Option A: Run as Python Scripts**
```bash
# From project root
python tasks/level1_task1_scrape_reviews.py
python tasks/level1_task2_clean_preprocess.py
python tasks/level1_task3_eda_reviews.py
# ... etc
```

**Option B: Run as Jupyter Notebooks**
```bash
# Launch Jupyter
jupyter notebook

# Navigate to tasks/ folder and open any .ipynb file
# Run cells top to bottom (each notebook is self-contained)
```

**Option C: Run All Tasks Sequentially**
```bash
# Create a runner script or use default execution via notebooks
```

## 📁 Project Structure

```
codveda-data-science/
├── README.md                           # This file
├── requirements.txt                    # Python dependencies
├── tasks/                              # Main task implementations
│   ├── level1_task1_scrape_reviews.py/.ipynb
│   ├── level1_task2_clean_preprocess.py/.ipynb
│   ├── level1_task3_eda_reviews.py/.ipynb
│   ├── level2_task1_regression_housing.py/.ipynb
│   ├── level2_task2_classification_churn.py/.ipynb
│   ├── level2_task3_clustering_churn.py/.ipynb
│   ├── level3_task1_time_series_decomposition.py/.ipynb
│   ├── level3_task2_price_smoothing.py/.ipynb
│   ├── level3_task3_forecasting.py/.ipynb
│   └── common_paths.py                 # Shared path resolution utility
├── data/                               # Generated datasets (created on first run)
│   ├── ethopian_airways_reviews.csv
│   ├── clean_ethiopian_airlines_data.csv
│   ├── processed_ethiopian_airlines_data.csv
│   └── ...
└── output/                             # Generated visualizations & reports (created on first run)
    ├── level1_eda_boxplot.png
    ├── level1_eda_histogram.png
    ├── level2_regression_results.csv
    ├── level2_confusion_matrix_lr.png
    ├── level3_trend_seasonality_residuals.png
    ├── level3_stock_price_forecast.png
    └── ...
```

## 🔧 Technologies & Libraries

- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: scikit-learn
- **Time Series**: statsmodels
- **Web Scraping**: requests, BeautifulSoup4

## 📈 Key Results & Insights

### Level 1: Data Collection & Exploration
- ✅ Successfully scraped 151+ Ethiopian Airlines reviews
- ✅ Cleaned data: 120 valid records with 7 engineered features
- ✅ Identified sentiment patterns, rating distributions, and review topics

### Level 2: Machine Learning Models
- ✅ **Best Regression Model**: Random Forest (R² = 0.876) vs Linear (0.667), Decision Tree (0.723)
- ✅ **Classification**: Logistic Regression and Random Forest both trained with detailed confusion matrices
- ✅ **Clustering**: 5 optimal clusters identified using Elbow method; customers segmented via K-means + PCA

### Level 3: Time Series Analysis
- ✅ **Decomposition**: Clear seasonal patterns and trend components in SBUX price
- ✅ **Smoothing**: Exponential smoothing outperforms simple moving average for noise reduction
- ✅ **Forecasting**: SARIMA model achieves RMSE of $4.42 with 95% confidence intervals

## 🛠️ Usage Examples

### Run Task 1 - Web Scraping
```bash
python tasks/level1_task1_scrape_reviews.py
```
**Output:** Scraped reviews saved to `data/ethopian_airways_reviews.csv`

### Run Task 2 - Data Preprocessing
```bash
python tasks/level1_task2_clean_preprocess.py
```
**Output:** Cleaned dataset to `data/clean_ethiopian_airlines_data.csv`

### Run Task 5 - Classification ML
```bash
python tasks/level2_task2_classification_churn.py
```
**Output:** Classification metrics CSV + confusion matrix PNG files to `output/`

### Run Task 9 - Time Series Forecasting
```bash
python tasks/level3_task3_forecasting.py
```
**Output:** Forecast plot saved to `output/level3_stock_price_forecast.png`

## 📝 Dependencies

All required packages are listed in `requirements.txt`:
```
pandas
numpy
matplotlib
seaborn
scikit-learn
statsmodels
requests
beautifulsoup4
```

## 🤝 Contributing & Notes

This project was created as part of the Codveda data science curriculum. Each task is independently executable and demonstrates a specific skill in the data science pipeline.

### Notes
- Tasks use relative path resolution for portability (see `common_paths.py`)
- Notebooks include markdown documentation for each cell
- Web scraping includes fallback to pre-downloaded dataset for robustness
- All ML models use train/test splits for validation

## 📄 License

This project is provided as-is for educational purposes.

## 👤 Author

Data Science Student | Codveda Curriculum

---

## 🎓 Learning Outcomes

After completing this project, you'll have experience with:
- ✅ Web scraping and data collection
- ✅ Data cleaning and feature engineering
- ✅ Exploratory data analysis (EDA)
- ✅ Regression modeling and evaluation
- ✅ Classification with confusion matrices
- ✅ Unsupervised clustering and dimensionality reduction
- ✅ Time series decomposition and forecasting
- ✅ Model comparison and performance metrics
- ✅ Data visualization best practices
- ✅ End-to-end machine learning pipeline
