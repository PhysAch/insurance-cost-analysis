# 🏥 Insurance Cost Analysis (EDA)

## 📌 Overview
This project performs an **Exploratory Data Analysis (EDA)** on a real-world medical insurance dataset. The primary goal is to uncover patterns, identify key factors affecting healthcare costs, and translate these findings into actionable business insights for insurance companies.

This repository currently contains the data exploration and visualization phases. *(A predictive Machine Learning model will be added in a future update).*

## 📊 Dataset
The project utilizes the **"Medical Cost Personal Datasets"**, containing 1,338 records with demographic and health information (Age, Sex, BMI, Children, Smoker, Region, Charges).

- **Original Source:** [Kaggle - Medical Cost Personal Datasets](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- **Direct Raw Link Used in Code:** [GitHub Raw URL](https://raw.githubusercontent.com/stedy/Machine-Learning-with-R-datasets/master/insurance.csv)

**Data Loading Strategy:**
The notebook dynamically fetches the data from the raw GitHub URL. However, a local copy is also provided in `data/raw/insurance.csv`. The code uses a `try-except` block to fetch from the URL first, falling back to the local file to ensure reproducibility in offline environments.

## 🛠️ Tools & Technologies
- **Language:** Python 3.x
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## 🔍 Methodology
1. **Data Loading & Inspection:** Fetching data and checking for missing values, data types, and basic statistics.
2. **Data Cleaning:** Ensuring data quality (no missing values were found in this dataset).
3. **Univariate Analysis:** Analyzing the distribution of individual features (e.g., age distribution, BMI spread, charge distribution).
4. **Bivariate & Multivariate Analysis:** Exploring relationships between features and the target variable (`charges`), such as the impact of smoking, BMI, and age on medical costs.
5. **Feature Engineering:** Creating new categorical bins (e.g., Age Groups) for deeper group-by analysis.

## 💡 Key Insights
Based on the EDA, here are the most critical business findings:
- **Smoking Status:** Smokers are charged significantly more (on average) than non-smokers, making it the strongest predictor of high medical costs.
- **BMI & Smoking Interaction:** The combination of high BMI (obesity) and smoking leads to the highest medical charges.
- **Age Correlation:** Medical charges show a steady upward trend with age, as expected.
- **Regional Impact:** While costs vary slightly by region, the differences are not as drastic as the impact of smoking or age.

*(Visualizations supporting these insights can be found in the `notebooks/` and `reports/figures/` directories).*

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/PhysAch/insurance-cost-analysis.git
   cd insurance-cost-analysis
   ```

2. **Create a virtual environment (Optional but recommended):**
   ```bash
   python -m venv .venv
   # Windows:
   .\.venv\Scripts\activate
   # Mac/Linux:
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```
   Navigate to `notebooks/01_exploratory_data_analysis.ipynb` and run the cells.

## 📁 Project Structure
```text
insurance-cost-analysis/
│
├── data/
│   └── raw/
│       └── insurance.csv        # Local fallback dataset
│
├── notebooks/
│   └── 01_exploratory_data_analysis.ipynb  # Main analysis notebook
│
├── reports/
│   └── figures/                 # Exported visualizations
│
├── .gitignore
├── README.md
└── requirements.txt
```

## 👤 Author
**Ahmad Cheshmbrah**
- LinkedIn: www.linkedin.com/in/ahmad-cheshmbrah
- GitHub: [@PhysAch](https://github.com/PhysAch)