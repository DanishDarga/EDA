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

## Data attribution and privacy

The dataset is the UCI Machine Learning Repository's HCV data: Lichtinghagen, R., Klawonn, F., & Hoffmann, G. (2020). *HCV data* [Dataset]. https://doi.org/10.24432/C5D612. It is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The records contain patient-level health measurements and disease categories. Although the source dataset is openly licensed, do not attempt to identify individuals. Review the notebook outputs before reusing or redistributing this project.

## Notes

The notebook contains exploratory and educational analyses. Model results are not medical advice and should not be used for diagnosis or treatment.
