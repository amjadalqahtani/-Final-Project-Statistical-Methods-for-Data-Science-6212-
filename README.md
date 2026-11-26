# What drives the price per m² of real estate in Riyadh? (2018 – 2023)
Final-Project Statistical Methods for Data Science-6212-(Amjad Alqahtani-448809788)

## Project overview
**Research question:** Which factors are related to the price per m² of real estate in Riyadh, and can we predict it?

The project cleans and describes the data, tests four hypotheses about property type, time, district and market activity,
and builds a model that predicts the price per m².

## Data

| | |
|---|---|
| Source | Saudi National Open Data Portal – <https://open.data.gov.sa/ar/datasets/view/ab6a0bda-431f-4851-bc06-230f4229e51f> |
| Original file | `quarter_report_SI.csv` – all of Saudi Arabia, 32,730 rows, 2018 Q1 – 2023 Q3 |
| File used | `riyadh_city_2018_2023.csv` – rows where city = Riyadh (10,814 rows, 11 columns) |
| Unit of observation | one district × property type × quarter |
| Target variable | average price per m² (SAR) |

## Repository contents

| File | Description |
|---|---|
| `Riyadh_RealEstate_Project.ipynb` | Full analysis (code, results, charts and interpretation) |
| `riyadh_city_2018_2023.csv` | Dataset used by the notebook |
| `requirements.txt` | Python libraries needed to run the code |
| `README.md` | This file |

## How to run

**Option 1 – on your computer**

1. Install Python 3.10 or newer.
2. Download or clone this repository, and keep all files in the same folder.
3. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
4. Open the notebook:
   ```
   jupyter notebook Riyadh_RealEstate_Project.ipynb
   ```
5. Run all cells: **Kernel → Restart & Run All**.

**Option 2 – Google Colab (no installation)**

1. Open <https://colab.research.google.com> and upload `Riyadh_RealEstate_Project.ipynb`.
2. Upload `riyadh_city_2018_2023.csv` using the **Files** panel on the left.
3. Click **Runtime → Run all**.

The random seed is fixed (`random_state=1000`), so the results are the same every time the notebook is run.
Tested with Python 3.13, pandas 3.0, statsmodels 0.15, scikit-learn 1.9 and matplotlib 3.11.

## Methods

1. **Data preparation:** removed constant columns, duplicates, rows with missing price or district
   (prices are hidden by the publisher when a district has ≤ 5 deeds), and kept the four main property types.
2. **Outliers:** IQR rule on ln(price per m²).
3. **Descriptive analysis:** summary statistics, skewness, Shapiro-Wilk normality test, and charts.
4. **Hypothesis tests:** Kruskal-Wallis (property type, district) and Spearman correlation (time, number of deeds).
5. **Model:** multiple linear regression of ln(price per m²) on property type, district and time, compared with a median baseline.
   80/20 train-test split; outlier bounds are computed on the training data only, and `total_price` is excluded to avoid data leakage.

## Main results

* All four null hypotheses were rejected. **District (location)** has the strongest effect on price, followed by **property type** and **time**.
* Apartments and villas cost about twice as much per m² as land, and prices rose every year from 2018 to 2023.
* The multiple linear regression reached **R² ≈ 0.85** and **MAE ≈ 620 SAR/m²** on the test data, compared with MAE ≈ 1,616 for the baseline.
* Holding other factors constant, prices rose about 12.6 % per year.

## Limitations

The data are district averages, not single deals; prices of districts with few deals are hidden; there are no property details such as area
or age; and the results apply to Riyadh city between 2018 and 2023 only.

## Use of AI tools

An AI assistant (Claude, by Anthropic) was used to help write some and simplify the Python code, and draft explanations.

