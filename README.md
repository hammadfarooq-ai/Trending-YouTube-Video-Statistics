# Trending YouTube Video Statistics - Complete Analysis

A comprehensive data analysis project for YouTube trending videos dataset, including data cleaning, preprocessing, exploratory data analysis (EDA), and predictive modeling.

## 📋 Project Overview

This project analyzes daily trending YouTube videos from multiple regions (US, GB, DE, CA, FR, RU, MX, KR, JP, IN) to understand patterns, trends, and factors that contribute to video success on YouTube.

## 🎯 Features

- **Data Loading & Exploration**: Loads and combines data from 10 different regions
- **Data Cleaning**: Handles missing values, removes duplicates, and cleans data
- **Data Preprocessing**: Feature engineering, encoding, and scaling
- **Exploratory Data Analysis (EDA)**: Comprehensive visualizations and statistical analysis
- **Predictive Analysis**: Machine learning models to predict views and likes

## 📊 Dataset

The dataset includes:
- Multiple regions: US, GB, DE, CA, FR, RU, MX, KR, JP, IN
- Daily trending videos data
- Features: views, likes, dislikes, comments, categories, publish dates, etc.
- Category mappings for each region

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Installation

1. Clone or download this repository

2. Install required packages:
```bash
pip install -r requirements.txt
```

### Running the Analysis

1. Open the Jupyter notebook:
```bash
jupyter notebook youtube_trending_analysis.ipynb
```

2. Run all cells sequentially (Cell → Run All) or execute cells one by one

3. The notebook will:
   - Load and combine data from all regions
   - Clean and preprocess the data
   - Generate comprehensive visualizations
   - Build and evaluate predictive models

## 📁 Project Structure

```
Trending YouTube Video Statistics/
│
├── data/
│   ├── USvideos.csv
│   ├── US_category_id.json
│   ├── GBvideos.csv
│   ├── GB_category_id.json
│   └── ... (other regional files)
│
├── youtube_trending_analysis.ipynb
├── requirements.txt
└── README.md
```

## 📈 Analysis Components

### 1. Data Loading & Exploration
- Loads CSV files from all 10 regions
- Combines datasets into a unified dataframe
- Loads category mappings from JSON files
- Provides basic dataset information

### 2. Data Cleaning
- Removes duplicate entries
- Handles missing values
- Converts date columns and extracts temporal features
- Cleans numeric columns and removes outliers
- Extracts text features (title length, description length, tag count)
- Calculates engagement metrics

### 3. Data Preprocessing
- Feature selection for modeling
- Categorical variable encoding
- Train-test split
- Feature scaling

### 4. Exploratory Data Analysis (EDA)
- Summary statistics
- Distribution visualizations
- Regional analysis
- Category analysis
- Correlation analysis
- Time series analysis
- Top channels and categories

### 5. Predictive Analysis
- **Random Forest Regressor**: Predicts video views
- **Gradient Boosting Regressor**: Predicts video likes
- **Linear Regression**: Baseline model for comparison
- Feature importance analysis
- Model evaluation metrics (R², RMSE, MAE)
- Prediction visualizations
- Residual analysis

## 🔧 Dependencies

- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **matplotlib**: Plotting and visualization
- **seaborn**: Statistical data visualization
- **scikit-learn**: Machine learning models and utilities
- **jupyter**: Interactive notebook environment

## 📊 Key Insights

The analysis reveals:
- Strong correlation between views, likes, and comments
- Music and Entertainment categories dominate trending videos
- Significant variation in average views across regions
- Videos typically trend within a few days of publishing
- Engagement metrics are strong predictors of video success

## 🤖 Models

1. **Random Forest Regressor** (Views Prediction)
   - Uses ensemble learning for robust predictions
   - Provides feature importance rankings

2. **Gradient Boosting Regressor** (Likes Prediction)
   - Sequential learning approach
   - Handles non-linear relationships

3. **Linear Regression** (Baseline)
   - Simple linear model for comparison

## 📝 Notes

- The dataset should be placed in the `data/` folder
- Ensure all CSV and JSON files are present before running
- The analysis may take several minutes depending on dataset size
- Some visualizations use sampling for large datasets to improve performance

## 🛠️ Customization

You can customize the analysis by:
- Adjusting model parameters in the predictive analysis section
- Modifying visualization styles and colors
- Adding new features or metrics
- Changing train-test split ratio
- Adding more regions if available

## 📄 License

This project is for educational and analysis purposes.

## 👤 Hammad Farooq

Created for analyzing YouTube trending video statistics.

## 🙏 Acknowledgments

- Dataset: Trending YouTube Video Statistics (Kaggle)
- Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn
