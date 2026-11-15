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
5. **Feature Engineering:** Creating a new `risk_group` category based on Smoking Status and BMI to uncover interaction effects.

---

## 📊 Executive Dashboard
*Below is the 2x2 dashboard summarizing the most critical findings:*

![Executive Dashboard](reports/figures/09_final_dashboard.png)
*(For a full interactive view, you can open the `reports/01_exploratory_data_analysis.html` file in your browser.)*

---

## 💡 Key Insights
Based on the EDA, here are the most critical business findings:
- **Smoking Status:** Smokers are charged roughly **5 times more** on average than non-smokers, making it the strongest predictor of high medical costs.
- **BMI & Smoking Interaction:** High BMI alone is not catastrophic, but the combination of high BMI (obesity) and smoking creates the absolute highest tier of medical charges.
- **Demographics are Misleading:** Age, gender, region, and family size have very weak predictive power on their own.
- **Data is Right-Skewed:** Because a small number of high-cost outliers drive the mean up, the **median** is the most reliable metric for typical pricing models.

## 💼 Business Recommendations
- **Risk-Based Pricing:** Insurance companies must heavily weight smoking status and BMI as the primary factors in premium calculation.
- **Targeted Interventions:** Implement wellness programs specifically targeting smokers with high BMI, as this segment poses the highest financial risk.
- **Data Strategy:** Avoid using basic demographics (gender, region, family size) as primary pricing variables, as they show weak statistical impact compared to lifestyle factors.

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/PhysAch/insurance-cost-analysis.git
   cd insurance-cost-analysis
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

```insurance-cost-analysis/
│
├── data/
│   └── raw/
│       └── insurance.csv        # Local fallback dataset
│
├── notebooks/
│   └── 01_exploratory_data_analysis.ipynb  # Main analysis notebook
│
├── reports/
│   ├── figures/                 # Exported visualizations (Dashboard, etc.)
│   └── 01_exploratory_data_analysis.html   # Standalone HTML report
│
├── .gitignore
├── README.md
└── requirements.txt
```
---

### 🚀 Next Steps & Future Roadmap
This repository currently covers the **EDA phase**. Future updates planned for this project include:
- **Advanced Statistics:** Applying inferential tests (T-test), Log transformations, and Spearman correlation.
- **Predictive Modeling:** Implementing Machine Learning models (e.g., Random Forest) to forecast medical charges.

## 👤 Author
**Ahmad Cheshmbrah**  
*Physics MSc | Aspiring Data Analyst*

- **LinkedIn:** [linkedin.com/in/ahmad-cheshmbrah](https://www.linkedin.com/in/ahmad-cheshmbrah)
- **GitHub:** [@PhysAch](https://github.com/PhysAch)
- **Email:** ahmad.che.1996@gmail.com
- **Location:** Mashhad, Iran