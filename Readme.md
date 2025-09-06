# **Predictive Analytics for Patient Health Scoring**

This project leverages machine learning to analyze Social Determinants of Health (SDOH) and their impact on a wide range of health outcomes. The primary goal is to build predictive and generative AI tools to convert patient SDOH data into accurate risk scores and actionable, non-clinical guidance.

## **Table of Contents**

* [Project Objective](https://www.google.com/search?q=%23project-objective-)  
* [Key Achievements](https://www.google.com/search?q=%23key-achievements-)  
* [Methodology](https://www.google.com/search?q=%23methodology-)  
* [Key Findings](https://www.google.com/search?q=%23key-findings-)  
* [Getting Started](https://www.google.com/search?q=%23getting-started-)  
  * [Prerequisites](https://www.google.com/search?q=%23prerequisites)  
  * [Data Files](https://www.google.com/search?q=%23data-files)  
  * [Execution](https://www.google.com/search?q=%23execution)  
* [Code Structure](https://www.google.com/search?q=%23code-structure-)  
* [Future Work](https://www.google.com/search?q=%23future-work-)

## **Project Objective 🎯**

To build predictive & generative AI tools that convert patient SDOH data into accurate health risk scores and provide actionable guidance for healthcare providers and care managers.

## **Key Achievements 🏆**

* **High-Accuracy Scoring System:** Engineered a predictive system using XGBoost & LightGBM with a high R-squared value (**R² \= 0.6510**), low Mean Absolute Error (**MAE 9.212**), and Root Mean Squared Error (**RMSE 4.246**) on patient SDOH data.  
* **Optimized Feature Selection:** Maximized model performance by training **37 distinct XGBoost models** through a rigorous forward selection process to identify the 15 most impactful predictors.  
* **Innovative Generative AI Tool:** Developed a GPT-4 few-shot tool to translate complex SDOH features into actionable healthcare guidance, demonstrating a practical application of Large Language Models (LLMs) in healthcare.

## **Methodology 🧠**

The analysis pipeline is implemented in the Final Code.ipynb Jupyter Notebook and follows a multi-stage approach:

1. **Data Integration & Preparation:**  
   * Multiple data sources, including Places (3).csv (health outcomes) and Census.csv (SDOH variables), are loaded and merged using TRACTFIPS as the geographic identifier.  
   * SDOH variables are manually categorized into key domains such as Health, Social, Economic, Education, and Infrastructure.  
2. **Iterative Modeling for Feature Importance:**  
   * Instead of a single model, **37 separate XGBoost Regressor models** are trained—one for each of the 37 health outcomes (e.g., Obesity, Diabetes, Asthma).  
   * The feature importance scores from each model are extracted and aggregated to identify which SDOH variables are the most influential *across all diseases*.  
3. **Domain & Topic-Level Analysis:**  
   * A separate analysis is performed using a combined dataset (SDOH+LifeExpectency.csv).  
   * Individual SDOH variables are mapped to higher-level **Domains** (e.g., "Economic Context") and **Topics** (e.g., "Income") to create composite scores.  
   * These scores are used to model life expectancy, providing a broader understanding of which social domains have the greatest impact on long-term health.

## **Key Findings 📊**

The analysis consistently identified factors related to **socioeconomic status** and **access to technology** as the most significant drivers of health outcomes.

The top 5 most impactful predictors across all 37 health conditions were:

1. **Household PC Ownership** (ACS\_PCT\_HH\_PC): A strong proxy for digital literacy, access to information, and economic stability.  
2. **Income Below 137% of Poverty Level** (ACS\_PCT\_HEALTH\_INC\_BELOW137): A direct measure of financial vulnerability.  
3. **Per Capita Income** (ACS\_PER\_CAPITA\_INC): An indicator of the overall economic health of a community.  
4. **Post-High School Education** (ACS\_PCT\_POSTHS\_ED): Correlates strongly with health literacy and employment opportunities.  
5. **Private Health Insurance Coverage** (ACS\_PCT\_PRIVATE\_ANY): A direct measure of healthcare access.

## **Getting Started 🚀**

To replicate this analysis, follow the steps below.

### **Prerequisites**

Ensure you have Python installed with the following libraries:

* pandas  
* xgboost  
* scikit-learn  
* shap  
* matplotlib  
* seaborn  
* tqdm  
* openpyxl

You can install them using pip:

pip install pandas xgboost scikit-learn shap matplotlib seaborn tqdm openpyxl

### **Data Files**

This project requires the following data files to be present in the same directory as the notebook:

* Places (3).csv  
* Census.csv  
* SDOH+LifeExpectency.csv  
* LifeExpectency\_Sub  
* SDOH\_2020\_RawData.csv  
* Raw Data for SDOH and Health Data \- Codebook of Fields.xlsx

### **Execution**

1. Clone or download the repository.  
2. Place all the required data files in the root directory.  
3. Open and run the Final Code.ipynb notebook in a Jupyter environment. The notebook is structured to run sequentially.

## **Code Structure Notebook: Final Code.ipynb**

* **Cells 1-29:** Aggregate feature importance analysis across 37 health outcomes.  
* **Cells 30-38:** Domain and topic-level analysis using life expectancy data.  
* **Cells 41-71:** Focused analysis on the impact of health insurance on life expectancy.  
* **Cells 72-End:** Final predictive model development using the identified top SDOH factors to predict a composite health score.

## **Future Work 🔮**

* **Model Deployment:** Package the final predictive models into an API for real-time risk scoring.  
* **LLM Integration:** Build a user-facing application that integrates the GPT-4 tool to provide care managers with automated, actionable guidance based on a patient's SDOH profile.  
* **Longitudinal Analysis:** Incorporate time-series data to track changes in SDOH and health outcomes over time.