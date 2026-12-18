# Lead Conversion Prediction

- **Intern:** Krishnan S
- **Domain:** Data Science with Python (26T-M2-DSP)
- **Project:** 26T-M2-DSP-P02, Lead Conversion Prediction
- **Program:** Megsyra Solutions internship

## Overview
A tuned Gradient Boosting model ranks potential customers by how likely they are to say yes to a phone campaign. It reaches a **test AUC of 0.816** and is served through a Gradio dashboard and API.

## Dataset
Public [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) data (bank-additional-full.csv) from a Portuguese bank's phone campaigns: 41,188 rows, 21 columns. It is not Megsyra data. The target is whether the client subscribed to a term deposit.

## How the six tasks fit the project
| Task | What it does | Main output | Repository |
|---|---|---|---|
| T1 | Clean and validate the data | Analysis-ready dataset | `T1_Data_Preparation` |
| T2 | Statistical tests and new features | Feature engineering report | `T2_Feature_Engineering` |
| T3 | Compare four models | Model comparison report | `T3_Model_Comparison` |
| T4 | Tune Gradient Boosting | Optimized ML model | `T4_Model_Optimization` |
| T5 | Explainability and bias check | Model interpretability report | `T5_Explainable_AI` |
| T6 | Dashboard and API | Deployable ML solution | `T6_Prediction_Pipeline_Dashboard` |

This repository holds the full end-to-end notebook; each task repository holds its own part.

## Key results
- 41,176 rows and 20 columns after cleaning; 11.3% of clients said yes.
- Earlier contact was strongly linked to saying yes: 63.8% against 9.3%.
- Tuned Gradient Boosting: CV AUC 0.800, test AUC 0.816, recall 0.649, precision 0.404.
- The most important input is nr.employed (people employed in the economy).
- The model is unreliable for seniors (over 60): it flags almost all of them as yes, so a person should review those scores.

![Permutation importance](images/importance.png)
![SHAP values](images/shap.png)
![Dashboard](images/dashboard.png)

## Files
- `Lead_Conversion_Project.ipynb`: the full project, T1 to T6
- `app.py`: the Gradio dashboard as a script
- `Lead_Conversion_Prediction_Project_Report.pdf`: the internship report
- `requirements.txt`, `images/`
- Data files made by the notebook: `clean_data.csv`, `features.csv`, `model_comparison.csv`, `best_model.pkl`

## How to run
1. Open `Lead_Conversion_Project.ipynb` in Google Colab.
2. Click **Runtime, Run all**. The first cell downloads the dataset.
3. The last cell prints a temporary public link for the dashboard. The link works only while the Colab session runs.
4. To run the dashboard as a script instead, put `clean_data.csv` and `best_model.pkl` next to `app.py` and run `python app.py`.

## Limitations
- The data is from a Portuguese bank (2008 to 2010), so it must be retrained on a company's own leads before real use.
- The test data was picked at random, not by date, so future performance may be lower.
- The model leans heavily on economic conditions, which change over time.
- With precision of 0.404, about 6 in 10 leads flagged as yes do not convert.
- Scores come from a class-balanced model and are not true probabilities.
