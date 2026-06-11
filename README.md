# Redwine-dataset-EDA

** Project Overview

This project performs a complete Exploratory Data Analysis (EDA) on the Portuguese "Vinho Verde" Red Wine dataset. The goal is to understand the relationships between physicochemical properties (acidity, alcohol, pH, sulphates, etc.) and wine quality scores.


** Dataset Information

PropertyDetailsSourceUCI Machine Learning RepositoryRows1,599 wine samplesColumns12 (11 features + 1 target)Targetquality (score from 0 to 10)Missing ValuesNoneDuplicates240 (removed)

** Features


fixed acidity, volatile acidity, citric acid
residual sugar, chlorides
free sulfur dioxide, total sulfur dioxide
density, pH, sulphates, alcohol
quality ← target variable



** EDA Steps Performed


✅ Data loading with correct separator (sep=';')
✅ Shape, dtypes, and column inspection
✅ Missing value analysis — no nulls found
✅ Duplicate detection and removal (240 duplicates removed)
✅ Descriptive statistics (df.describe())
✅ Quality distribution — identified imbalanced dataset
✅ Correlation heatmap with annotations
✅ Distribution plots (histplots for all features)
✅ Univariate, Bivariate & Multivariate analysis
✅ Pairplot across all features
✅ Categorical plots (alcohol vs quality)
✅ Scatter plot (alcohol vs pH, colored by quality)



**  Key Findings


Alcohol has the strongest positive correlation with quality (r ≈ 0.47) — higher alcohol = better wine
Volatile acidity negatively impacts quality (r ≈ -0.39) — too much acidity makes wine taste bad
Dataset is imbalanced — quality 5 and 6 make up ~82% of all samples
Sulphates show moderate positive correlation with quality (r ≈ 0.25)
Citric acid positively correlates with quality — adds freshness to wine
Chlorides and residual sugar have significant outliers
Fixed acidity is right-skewed — log transformation recommended before ML modeling



** Visualizations

PlotPurposeCorrelation HeatmapShows relationships between all 12 featuresHistplots (all features)Distribution shape of each variablePairplotAll-vs-all scatter + distributionCatplot (box)Alcohol levels across quality groupsScatterplotAlcohol vs pH colored by qualityCountplotWine quality class distribution


** Tech Stack

Python 3.x
Pandas      — data loading, cleaning, analysis
NumPy       — numerical operations
Matplotlib  — base plotting
Seaborn     — statistical visualizations


** How to Run

bash# 1. Clone the repository
git clone https://github.com/ayudixit1207/red-wine-eda.git
cd red-wine-eda

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn

# 3. Open the notebook
jupyter notebook RED_WINE.ipynb


Note: The dataset uses semicolon (;) as separator. Make sure to load it as:

pythondf = pd.read_csv('winequality-red.csv', sep=';')




📁 Project Structure

red-wine-eda/
│
├── RED_WINE.ipynb          # Main EDA notebook
├── winequality-red.csv     # Dataset
└── README.md               # Project documentation


** Dataset Source


UCI ML Repository: Wine Quality Dataset
Original Paper: P. Cortez et al. — "Modeling wine preferences by data mining from physicochemical properties"



👤 Author

Aayush Dikshit
B.Tech CSE (Data Science) — ABES Engineering College, Ghaziabad
