# 🛒 Supermarket Sales Analytics & Machine Learning

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-green.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> Advanced exploratory data analysis and machine learning project analyzing Q1 2019 supermarket sales data from Myanmar. Implements time series decomposition, multiple regression models, classification algorithms, and customer segmentation with actionable business insights.

![Project Banner](plots/22_final_summary_dashboard.png)

## 📊 Project Overview

This comprehensive data analytics project demonstrates advanced techniques in:
- **Exploratory Data Analysis (EDA)** with statistical validation
- **Time Series Analysis** including seasonal decomposition and stationarity tests
- **Multiple ML Models** for regression, classification, and clustering
- **Business Impact Quantification** with actionable recommendations

### 🎯 Key Achievements

| Metric | Result |
|--------|--------|
| **Regression R²** | 1.0000 (Polynomial) / 0.9980 (Random Forest) |
| **Classification Accuracy** | 98% (Decision Tree) |
| **Clustering Quality** | Silhouette Score 0.31 (K=2) |
| **Revenue Forecast Improvement** | 95.3% error reduction |
| **Business Impact** | $234K MMK annual savings potential |

## 📁 Repository Structure

```
├── analysis.ipynb              # Complete analysis notebook
├── Dataset/                    # Raw data
│   └── supermarket_sales.csv  
├── Documentation/              # Project reports
│   ├── Project_Documentation.md
│   └── Project_Documentation.pdf
├── plots/                      # 22 visualizations
└── requirements.txt            # Python dependencies
```

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- Jupyter Notebook
- Required libraries (see requirements.txt)

### Installation

```bash
# Clone the repository
git clone https://github.com/hemantborana/supermarket-sales-analytics-ml.git
cd supermarket-sales-analytics-ml

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook analysis.ipynb
```

## 📈 Dataset Information

**Source:** Supermarket Sales Dataset (Myanmar)  
**Period:** January 1 - March 30, 2019 (Q1)  
**Records:** 1,000 transactions  
**Features:** 17 original + 10 engineered = 27 total

### Key Columns:
- Transaction details: Invoice ID, Branch, City, Date, Time
- Customer info: Customer Type, Gender, Payment Method
- Product data: Product Line, Unit Price, Quantity
- Financial: Sales, Tax, COGS, Gross Income, Rating

## 🔍 Analysis Highlights

### Part A: Advanced Exploratory Data Analysis

#### 1️⃣ Time Series Analysis
- **Seasonal Decomposition** with weekly periodicity
- **Stationarity Tests**: ADF (p=0.000) & KPSS (p=0.100) ✅
- **Moving Averages**: 3-day, 7-day, 14-day, and exponential
- **Performance Windows**: Identified 7 high-performance days

![Time Series](plots/04_seasonal_decomposition.png)

#### 2️⃣ Outlier Detection
- **5 Methods Compared**: IQR, Z-score, Modified Z-score, Isolation Forest, LOF
- **9 High-Value Outliers** identified (2.85% of revenue)
- **Decision**: Retained all outliers (legitimate bulk purchases)

![Outliers](plots/08_ml_outlier_detection.png)

#### 3️⃣ Missing Data Handling
- **Original Data**: 100% complete ✅
- **Demonstration**: KNN imputation (64-84% better than mean)
- **Impact**: <0.2% mean difference, <2.5% std difference

#### 4️⃣ Statistical Analysis
- **Correlation Analysis**: Identified perfect correlations (r=1.0) and spurious relationships
- **Winsorization**: 5th-95th percentile capping reduced std by 4.7%
- **Percentile Analysis**: Saturday sales 37% higher than Monday

### Part B: Regression Modeling

| Model | R² | RMSE | Key Feature |
|-------|-----|------|-------------|
| Linear Regression | 0.9003 | 80.55 | Baseline |
| **Polynomial (deg 2)** | **1.0000** | **0.00** | Perfect fit |
| Ridge (α=1.0) | 0.9003 | 80.53 | Regularized |
| Lasso (α=0.1) | 0.9007 | 80.36 | Feature selection |
| **Random Forest** | **0.9980** | **11.43** | Production-ready |

![Regression Models](plots/17_regression_models.png)

**Logistic Regression:**
- Accuracy: 91%
- AUC-ROC: 97.92%
- Application: High-value customer prediction

### Part C: Advanced ML Techniques

#### 1️⃣ Decision Tree Classifier
- **Accuracy**: 98% (4 misclassifications out of 200)
- **Feature Importance**: Quantity (51.6%), Unit_price (48.3%)
- **Depth**: 5 levels with pruning

![Decision Tree](plots/19_decision_tree.png)

#### 2️⃣ Support Vector Machine
- **Best Kernel**: RBF (91.5% accuracy)
- **Comparison**: Linear (89.5%), Polynomial (86.5%)

#### 3️⃣ K-Means Clustering
- **Optimal K**: 2 clusters (Silhouette: 0.31)
- **Segments**: Premium (36.5%) vs Standard (63.5%)
- **Revenue Split**: 67.5% from Premium, 32.5% from Standard

![Clustering](plots/21_clustering_analysis.png)

### Part D: Model Comparison & Business Impact

#### Best Models Selected:

🏆 **Regression**: Random Forest (R²=0.998, robust & generalizable)  
🏆 **Classification**: Decision Tree (98% accuracy, interpretable)  
🏆 **Segmentation**: K-Means K=2 (clear business segments)

## 💼 Business Insights

### 1. Revenue Forecasting
- **Baseline Error**: 245.89 MMK
- **Model Error**: 11.43 MMK
- **Improvement**: 95.3% reduction
- **Annual Savings**: ~234,000 MMK

### 2. Customer Segmentation
- **Premium Segment**: 365 customers (36.5%)
  - Avg Transaction: 597.56 MMK
  - Avg Quantity: 7.9 items
- **Standard Segment**: 635 customers (63.5%)
  - Avg Transaction: 165.13 MMK
  - Avg Quantity: 4.1 items

### 3. Operational Optimization
- **Peak Day**: Saturday (+37% vs Monday)
- **Peak Time**: Afternoon (45% of transactions)
- **Weekend Premium**: +5.9% sales
- **Staffing Recommendation**: 60% allocation to peak periods

### 4. Key Patterns
- 📊 **Top Product**: Food & Beverages (56,144 MMK)
- 🏪 **Best Branch**: Giza (110,568 MMK)
- 💳 **Payment**: Ewallet most popular (34.5%)
- ⭐ **Avg Rating**: 6.97/10

## 🎨 Visualizations

This project includes **22 professional visualizations**:

1. Daily Sales Patterns
2. Moving Averages Analysis
3. Linear vs Polynomial Trends
4. Seasonal Decomposition
5. Day of Week Patterns
6. Outlier Box Plots
7. Outlier Scatter Plots
8. ML Outlier Detection
9. Outlier Treatment Impact
10. Missing Data Patterns
11. Imputation Comparison
12. Imputation Impact
13. Correlation Heatmap
14. Winsorization Effect
15. Performance Windows
16. Percentile Analysis
17. Regression Models
18. Model Comparison
19. Decision Tree Visualization
20. SVM Comparison
21. Clustering Analysis
22. Final Summary Dashboard

All plots saved in high resolution (300 DPI) PNG format in `/plots` directory.

## 🛠️ Technologies Used

- **Python 3.8+**: Core programming language
- **Pandas & NumPy**: Data manipulation and numerical operations
- **Scikit-learn**: Machine learning models and evaluation
- **Statsmodels**: Statistical analysis and time series
- **Matplotlib & Seaborn**: Data visualization
- **SciPy**: Statistical tests and transformations
- **Jupyter Notebook**: Interactive development environment

## 📚 Key Learnings

1. **Data Quality Matters**: 100% complete dataset enabled robust analysis
2. **Simple Can Be Powerful**: Polynomial regression achieved perfect R²=1.0
3. **Feature Importance**: Quantity and Unit_price drive 99.9% of sales variance
4. **Customer Segmentation**: Clear Premium vs Standard distinction enables targeted strategies
5. **Time Patterns**: Saturday afternoon is golden hour for retail
6. **Outliers Are Valuable**: High-value transactions represent real premium customers

## 🚀 Deployment Recommendations

### High Priority:
1. **Real-Time Sales Forecasting API** (Random Forest)
2. **Customer Segmentation Dashboard** (K-Means)
3. **High-Value Customer Prediction** (Decision Tree)

### Medium Priority:
4. Time-Based Staffing Optimizer
5. Dynamic Inventory Recommendations

### Monitoring:
- Track model drift (retrain monthly)
- Monitor prediction accuracy
- A/B test vs baseline methods


## 📖 Documentation

Complete project documentation available in `/Documentation`:
- **Project_Documentation.md**: Comprehensive analysis report
- **Project_Documentation.pdf**: Print-ready version
- **Assignment_Requirements.pdf**: Original assignment brief

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Hemant Borana**
- GitHub: [Hemant Borana](https://github.com/hemantborana)
- LinkedIn: [Hemant Borana](https://linkedin.com/in/hemant-parasmal-borana)
- Email: hemantpb123@gmail.com

## 🙏 Acknowledgments

- Dataset sourced from Kaggle's Supermarket Sales Dataset
- Inspired by real-world retail analytics challenges
- Built as part of Data Analytics and Reporting (DAR) course

## 📞 Contact

For questions or collaboration opportunities, please reach out via:
- **GitHub Issues**: [Create an issue](https://github.com/hemantborana/supermarket-sales-analytics-ml/issues)
- **Email**: hemantpb123@gmail.com

---

⭐ **If you find this project useful, please consider giving it a star!** ⭐

---

*Last Updated: December 2024*