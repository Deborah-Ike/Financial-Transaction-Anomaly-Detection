# Financial Transaction Anomaly Detection

## Project Overview

This project uses Python and machine learning to identify unusual financial transactions and automate basic audit analytics procedures.

The aim is to demonstrate how transaction data can be cleaned, validated, analysed and prioritised for further investigation.

The project uses an Isolation Forest model to detect unusual transaction patterns, followed by automated data quality checks, batch processing and SQL analysis.

## Objectives

- Explore and understand financial transaction data.
- Identify and handle missing values.
- Build a repeatable data preprocessing pipeline.
- Apply Isolation Forest for anomaly detection.
- Evaluate model predictions against available labels.
- Automate data quality checks and batch processing.
- Generate explanations for flagged transactions.
- Use SQL to summarise and investigate flagged transactions.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Isolation Forest
- SQLite
- SQL
- Joblib

## Project Workflow

### 1. Data Exploration

The dataset contains 500,000 transaction records and 8 columns.

Initial exploration includes:

- Reviewing dataset structure and data types.
- Identifying missing values.
- Examining numerical distributions.
- Understanding transaction patterns and potential anomalies.

The transaction amount and location distance columns contain approximately 8% missing values each.

### 2. Data Preprocessing

A Scikit-learn preprocessing pipeline handles numerical and categorical features.

Numerical features:
- Median imputation.
- Robust scaling.

Categorical features:
- One-hot encoding.
- Unknown categories are handled without breaking the pipeline.

Using a pipeline ensures consistent preprocessing during training and subsequent scoring.

### 3. Anomaly Detection

An Isolation Forest model is used to identify unusual transaction patterns.

Model configuration:
- 200 estimators.
- Contamination set to 0.5%.
- Random state set to 42.

The contamination parameter represents the assumed proportion of anomalies and can be adjusted depending on the intended use case.

The model produces anomaly scores, allowing flagged transactions to be ranked for review.

### 4. Model Evaluation

Model predictions are compared against the available `is_fraud` labels using precision, recall and F1-score.

The initial evaluation uses the same records for training and prediction. Therefore, the reported metrics are preliminary in-sample results, not an independent estimate of performance on unseen transactions.

The dataset is also highly imbalanced, with normal transactions making up the majority of records. Accuracy is therefore not a sufficient measure of model performance.

### 5. Automated Data Quality Checks

A reusable Python function performs validation checks before transaction data is processed.

Checks include:

- Required columns are present.
- Duplicate rows are identified.
- Negative transaction amounts are identified.
- Negative account ages are identified.
- Negative previous transaction counts are identified.
- Transaction hours fall between 0 and 23.
- Weekend values are either 0 or 1.
- Device types match the expected categories.
- Required fields do not contain missing values.
- Missing-value percentages are within the defined tolerance.
- Duplicate transaction identifiers are checked when an identifier column is available.

The missing-value threshold is set at 10% for this project. This is a project-defined tolerance used to flag datasets for review, not a universal audit standard. Transaction amount and location distance are allowed to contain missing values within this threshold because the preprocessing pipeline handles them through median imputation.

### 6. Automated Batch Processing

The trained pipeline is saved using Joblib so it can be reused without retraining.

A reusable function processes transaction data by:

1. Running data quality checks.
2. Scoring transactions using the saved model.
3. Identifying anomalies.
4. Assigning High and Medium review priorities.
5. Generating rule-based explanations.
6. Saving flagged transactions to CSV.
7. Producing a text-based audit working paper.

The available dataset is divided into three simulated batches to demonstrate repeatable processing. These batches are slices of one CSV file, not separate monthly datasets or genuinely new transaction records.

In a real application, each batch would be loaded from a new source file and processed using the same function.

### 7. Risk Prioritisation

Flagged transactions are assigned High or Medium review priorities using their anomaly scores.

The lowest 10% of anomaly scores among flagged transactions are assigned High priority because lower Isolation Forest scores indicate more unusual observations.

These categories are prioritisation labels for investigation. They do not confirm fraud or establish that a transaction is genuinely suspicious.

### 8. SQL Analysis

Flagged transactions are loaded into an SQLite database for further analysis.

SQL queries are used to:

- Summarise flagged transactions by batch.
- Compare High and Medium review priorities.
- Calculate average transaction amounts.
- Identify the highest-priority transactions occurring at night.

This demonstrates how SQL can support the investigation and reporting of analytical findings.

## Key Skills Demonstrated

- Data extraction and exploration
- Data cleaning and preprocessing
- Data validation and quality assurance
- Python automation
- Pandas data manipulation
- Machine learning and anomaly detection
- SQL querying and aggregation
- Model persistence using Joblib
- Audit-focused documentation
- Interpretation of analytical results

## How to Run

1. Clone or download this repository.
2. Install the required Python packages:

```bash
pip install pandas numpy matplotlib scikit-learn joblib jupyter
```

3. Place `anomaly.csv` in the project directory.
4. Open the Jupyter Notebook.
5. Run the notebook cells in order.

SQLite is included with Python and does not require a separate installation.

## Project Structure

```text
financial-audit-anomaly-detection/
│
├── anomaly_detection_using_isolation_forest.ipynb
├── anomaly.csv
├── requirements.txt
├── README.md
│
└── .gitignore
```

Generated model files and audit outputs can be recreated by running the notebook, so they do not need to be committed to the repository.

Only include the dataset if its licence permits redistribution. Do not upload confidential or personally identifiable transaction data.

## Limitations

- The model is unsupervised and its flagged transactions require human investigation.
- The initial evaluation is in-sample and should not be treated as an independent performance estimate.
- The contamination parameter is an assumption that affects the number of flagged records.
- The risk tiers are project-defined review priorities.
- The three batches are simulated using one dataset.
- The dataset may not represent the complexity of real financial transaction environments.

## Disclaimer

This is an educational portfolio project demonstrating Python-based data analytics, anomaly detection, automation and SQL analysis. Flagged transactions are not confirmed cases of fraud and should be investigated before any audit conclusion is reached.
