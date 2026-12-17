# Data Science with Python Internship — Task 2

## Titanic Dataset Analysis

This project follows the supplied Task 2 brief. It loads the Kaggle Titanic `train.csv`, cleans missing values (especially `Age`), answers the required survival questions and creates the required charts:
- Bar chart of survival by gender
- Bar chart of survival by passenger class
- Histogram of passenger ages

It also calculates survival rates by age group and provides an optional class-and-gender comparison.

## Files
- `Titanic_Data_Analysis_Task_2.ipynb` — complete Jupyter Notebook with explanations, analysis and plots.
- `requirements.txt` — Python dependencies.
- `README.md` — setup and submission instructions.

## Dataset setup
1. Download `train.csv` from https://www.kaggle.com/competitions/titanic/data
2. Sign in to Kaggle and accept the competition rules if requested.
3. Put `train.csv` in the same folder as the notebook.
4. Open the notebook in Jupyter or upload it to Google Colab. In Colab, the notebook prompts you to upload `train.csv` if it is not already present.
5. Run all cells from top to bottom.

## Run locally
```bash
python -m pip install -r requirements.txt
jupyter notebook
```
Open `Titanic_Data_Analysis_Task_2.ipynb` and choose **Kernel → Restart & Run All** (or the equivalent in your notebook environment).

## Expected output
- Dataset preview and missing-value summary
- Cleaned dataset preview
- Summary tables for gender, class and age-group survival rates
- Required three charts plus an additional comparison chart
- Printed findings generated from the dataset
- Optional CSV exports of cleaned data and summary tables

## Important for submission
The notebook is prepared, but the analysis results and plots are generated when you run it with the Kaggle dataset. Run all cells and save the notebook with outputs before submitting. Include the actual `train.csv` only if your instructor requests it and the dataset's terms permit redistribution. Do not invent results or screenshots.

## Task deliverable checklist
- [ ] Jupyter Notebook includes data cleaning steps.
- [ ] Analysis answers who survived more by gender.
- [ ] Analysis evaluates passenger class and survival.
- [ ] Analysis calculates survival by age group.
- [ ] Gender survival bar chart is present.
- [ ] Class survival bar chart is present.
- [ ] Passenger age histogram is present.
- [ ] Notebook has been run and saved with outputs.
