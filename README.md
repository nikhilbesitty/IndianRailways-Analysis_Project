# 🚆 Indian Railways Train Schedule Analysis (December 2017)

## 📌 Project Overview

This project focuses on analyzing Indian Railways train schedule data from December 2017 using Python, Data Analytics, Exploratory Data Analysis (EDA), and Machine Learning.

The main objective is to explore train routes, station activity, journey distances, average speeds, and stopping patterns, along with predicting train categories using classification algorithms.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data cleaning and manipulation
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Machine Learning models

## 📂 Project Workflow

1. Data Loading
2. Data Cleaning and Preprocessing
3. Feature Engineering
4. Exploratory Data Analysis (EDA)
5. Analysis of Five Key Objectives
6. Machine Learning Classification
7. Model Evaluation and Comparison
8. Final Conclusions

## 📊 Exploratory Data Analysis (EDA)

The following analyses and visualizations are performed:

- Distribution of train route distances.
- Average speed comparison across train categories.
- Correlation heatmap of numerical features.
- Relationship between route distance and number of stops.
- Outlier detection using the IQR method.
- Descriptive statistical analysis.

## 🎯 Five Analytical Objectives

1. **Longest and Shortest Routes:** Identify the top 10 longest and shortest train routes.
2. **Busiest Railway Stations:** Find the top 10 stations based on the number of unique trains stopping there.
3. **Common Origins and Destinations:** Identify the most frequently used starting and ending stations.
4. **Speed Comparison:** Compare average speeds across Special, Mail/Express, and Superfast trains.
5. **Stops and Halt Analysis:** Analyze the relationship between route distance, number of stops, and average halt time.

## 🤖 Machine Learning Models

The project uses five classification algorithms to predict train categories based on operational features.

### Models Implemented

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Random Forest Classifier
5. Decision Tree Classifier

### Model Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

The models are compared using macro F1-score to identify the best-performing classifier.

## 📁 Dataset Information

- **Dataset Name:** `train.csv`
- **Time Period:** December 2017
- **Data Structure:** Train and station-level schedule information.
- **Target Variable:** Train Category (Special, Mail/Express, Superfast).

## ⚙️ Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/indian-railways-analysis.git
```

### Step 2: Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### Step 3: Run the Project

Place `train.csv` in the project directory and execute:

```bash
python train_analysis.py
```

## 📂 Project Structure

```text
Indian-Railways-Analysis/
│
├── train.csv
├── train_analysis.py
├── README.md
└── visualizations/
```

## 🔍 Key Insights

- Superfast trains generally show higher average speeds.
- Special trains may have higher stopping frequency per 100 km.
- Major railway junctions handle a high number of trains.
- Route distance and stopping patterns provide useful insights into train operations.
- Five classification models are evaluated to determine the best-performing model.

## ⚠️ Limitations

- The dataset represents only December 2017.
- Train names are truncated in the original dataset.
- Real-time delays and seasonal variations are not included.
- Train categories are derived from train numbers and may not perfectly represent actual service classifications.
- Model performance may vary because of the relatively small test dataset.

## 🏁 Conclusion

This project demonstrates the application of Python, Data Analytics, EDA, and Machine Learning to Indian Railways schedule data.

It provides insights into railway routes, station traffic, train speeds, and stoppage patterns while comparing five classification algorithms for train category prediction.

---

**Project Domain:** Data Analytics | Exploratory Data Analysis | Machine Learning

**Language:** Python

**Dataset Period:** December 2017
