# Diabetes Prediction System

An end-to-end machine-learning classification project using the full CDC BRFSS 2015 Diabetes Health Indicators binary dataset.

## Objective
Classify the survey-derived `Diabetes_binary` indicator:
- `0`: No diabetes
- `1`: Diabetes or prediabetes

This is an educational classification project, **not a medical diagnosis tool**.

## Dataset
- Name: CDC Diabetes Health Indicators (UCI dataset 891)
- Official source: https://archive.ics.uci.edu/dataset/891
- File: `diabetes_binary_health_indicators_BRFSS2015.csv`
- Required full dataset: 253,680 rows, 21 predictors and one target column.
- Survey source: BRFSS 2015.

The dataset CSV is not included in this repository. Download the full binary CSV from the official UCI source and upload it when the notebook asks for it.

## Project workflow
1. Dataset loading and inspection
2. Exploratory data analysis with five plots
3. Stratified 80/20 train-test split
4. Preprocessing pipelines
5. Logistic Regression and Random Forest training
6. Evaluation using accuracy, precision, recall, F1, ROC-AUC, PR-AUC and confusion matrices
7. Two hypothetical prediction examples
8. Conclusion, fairness and limitations

## Models
- Logistic Regression with median imputation, StandardScaler and class weighting.
- Random Forest with median imputation and balanced subsampling class weights.

The final test set is kept separate from model fitting and tuning.

## Run instructions
### Google Colab
1. Open `Diabetes_Prediction.ipynb` in Google Colab.
2. Run cells from top to bottom.
3. When prompted, upload `diabetes_binary_health_indicators_BRFSS2015.csv`.
4. Wait for both models to train and for the evaluation plots to appear.

### Local Jupyter
1. Install dependencies: `pip install -r requirements.txt`
2. Put the CSV in the same directory as the notebook.
3. Start Jupyter and run all cells.

## Files
- `Diabetes_Prediction.ipynb` — complete notebook
- `Project_Summary.pdf` — one-page project summary
- `requirements.txt` — Python dependencies

## Limitations and responsible use
The target is self-reported and survey-derived, not a clinically verified diagnosis. The survey is from 2015 and may not represent current populations. Demographic fairness, prevalence shifts, probability calibration and lack of external clinical validation are important limitations. Do not use this model for diagnosis or treatment decisions.

## Dataset citation
Centers for Disease Control and Prevention (CDC), Behavioral Risk Factor Surveillance System (BRFSS) 2015; UCI Machine Learning Repository, Diabetes Health Indicators, dataset 891: https://archive.ics.uci.edu/dataset/891
