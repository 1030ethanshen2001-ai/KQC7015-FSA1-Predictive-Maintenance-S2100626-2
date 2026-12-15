# Ensemble Learning for Predictive Maintenance of Industrial Equipment

KQC7015 Machine Learning | Final Summative Assessment 1

[View the executed notebook](Maintenance.ipynb) for data preparation, model selection, evaluation and all four figures. The target describes hourly observations labelled for the next seven days. Multiple observations may refer to one incident.

## Reproduce the analysis

1. Download [Predictive maintenance for industrial equipment by awaisirfan01](https://www.kaggle.com/datasets/awaisirfan01/predictive-maintenance-for-industrial-equipment) from Kaggle. Extract `industrial_sensor_data_messy.csv` beside the notebook. The dataset is distributed separately.
2. In a Python 3.14 virtual environment, run `python -m pip install -r requirements.txt` from the repository directory.
3. Open `Maintenance.ipynb` in PyCharm or Jupyter, select that environment as the kernel, restart it and run all cells in order. Use the notebook folder as the working directory.

## Expected results

The CSV contains 5,000 rows and 483 positive labels. The chronological test period has 1,000 rows and 92 positives. At 0.50 the forest detects six positives with 45 false alerts. Logistic regression has the highest test average precision (0.1343). Training times vary by run.

The notebook generates four PNG charts and five CSV outputs in the working directory. Repeated runs replace those generated files. No previous outputs are required.

OpenAI Codex assisted with code, analysis and documentation.
