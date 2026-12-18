# Hepatitis C Exploratory Data Analysis

This project explores a hepatitis C dataset through data cleaning, exploratory data analysis, statistical hypothesis testing, and a Random Forest classification example. The analysis is in [`Hepatitis_Final.ipynb`](Hepatitis_Final.ipynb), and its input data is [`HepatitisCdata.csv`](HepatitisCdata.csv).

## Project contents

- `Hepatitis_Final.ipynb` — analysis, visualizations, hypothesis tests, and model evaluation
- `HepatitisCdata.csv` — dataset used by the notebook
- `requirements.txt` — Python packages needed to run the notebook

## Run the notebook

Use Python 3.10 or later. From this folder, create and activate a virtual environment, then install the dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab Hepatitis_Final.ipynb
```

Keep `HepatitisCdata.csv` beside the notebook. The notebook reads it using a relative path.

## Data and privacy

The CSV contains row-level health measurements and disease categories. This repository is private; do not make it public or share the dataset unless you have verified its source, license, and permission to redistribute it. Review notebook outputs before sharing as well.

## Notes

The notebook contains exploratory and educational analyses. Model results are not medical advice and should not be used for diagnosis or treatment.
