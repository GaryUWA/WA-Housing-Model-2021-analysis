# WA-Housing-Model-2021-analysis

## Project Overview
A suburb-level model of 2021 WA rents that measures how location, housing type and population characteristics relate to rent, and maps where rents differ from what those factors predict.

**Questions:**
1. What explains differences in median weekly rent across Western Australian suburbs?
2. Which suburbs rent above or below what their profile predicts?

This repository covers data preparation, exploratory analysis and modelling. It is the first part of a three-repository portfolio project:
1. **`WA-Housing-Model-2021-analysis` (this repo):** data preparation, analysis and model training.
2. **`WA-Housing-Model-2021-service`:** a Flask API that serves the trained model.
3. **`WA-Housing-Model-2021-dashboard`:** a Streamlit dashboard for exploring rents and testing scenarios.

*The analysis uses the 2021 ABS Census and describes rents at that time, not current market conditions.*

## Tech Stack
* **Data processing:** [Pandas](https://pandas.pydata.org) and [NumPy](https://numpy.org)
* **Geospatial:** [GeoPandas](https://geopandas.org) (suburb boundaries, projected to GDA2020 / GA Lambert, EPSG:7845)
* **Statistics:** [statsmodels](https://www.statsmodels.org) (OLS regression) and [libpysal](https://pysal.org/libpysal/) / [esda](https://pysal.org/esda/) (Moran's I)
* **Machine learning:** [scikit-learn](https://scikit-learn.org) (Random Forest, area-based cross-validation, permutation importance)
* **Visualisation:** [Matplotlib](https://matplotlib.org) and [Seaborn](https://seaborn.pydata.org)
* **Serialisation:** [Joblib](https://joblib.readthedocs.io)

## Methodology
* **Data:** 2021 Census tables for WA suburbs and localities, plus ABS suburb boundaries.
* **Target:** ABS median weekly rent (\$/week).
* **Features:** 16 suburb characteristics, covering:
  * income, education, unemployment, age and household size
  * dwelling mix, bedrooms and vehicles
  * renting, social housing and unoccupied dwellings
  * recent movers and public transport use
  * distance to the Perth CBD and population density
* **Suburb filter:** suburbs with at least 20 renting households and a known median rent. That is 611 of 1,701 suburbs, but they contain 98.6% of WA's renting households.

The work is split across three notebooks:
1. **[01_data_preparation.ipynb](./notebooks/01_data_preparation.ipynb):** loads the Census tables, builds the features, filters suburbs, adds location features and exports the model dataset.
2. **[02_exploratory_analysis.ipynb](./notebooks/02_exploratory_analysis.ipynb):** rent distribution, rent-to-income ratio, correlations, an explanatory OLS regression and spatial clustering (Moran's I).
3. **[03_modelling.ipynb](./notebooks/03_modelling.ipynb):**
   * compares a baseline, linear regression and a Random Forest using area-based cross-validation
   * measures feature importance
   * maps where rents differ from predictions
   * exports the final model

## Key Results
* **Explanation:** the 16 features explain about 82% of the variation in rent in the OLS model. Education, density, bedrooms and flats are associated with higher rent; higher shares of rented, social and unoccupied dwellings with lower rent.
* **Prediction:** tested on areas the model had not seen, the Random Forest explains about 77% of the variation in rent, with an average error of about \$35/week. A random split would overstate this (about 81%), because rent is strongly clustered (Moran's I 0.68).
* **Most important features:** household income, population density and the share of residents with a degree.
* **Where rents differ from predictions:**
  * **Higher:** wealthy coastal Perth and the South West coast.
  * **Lower:** mining company towns and Rottnest Island.
  * **Both:** the Pilbara.
* **Affordability:** the typical suburb's median rent is about 19% of median household income. Ten suburbs are at or above 30%, mostly regional and coastal centres.

## Limitations
* **Suburb-level medians:** results describe suburbs, not individual properties or households.
* **2021 snapshot:** rents and suburb profiles have changed since the Census.
* **Associations, not causes:** the models show which features are linked to rent, not what changes it.
* **Non-market rents:** about 45 suburbs have rents under \$150/week, mostly remote communities with social housing and mining towns with employer-subsidised housing. They are kept in the data but are hard to predict.
* **Small suburbs excluded:** suburbs with fewer than 20 renting households are left out, because their medians are unreliable.
* **Rent-to-income is a guide only:** median rent covers renting households, while median income covers all households.

## Getting Started (Reproducibility)
To run this analysis locally, ensure you have Python 3.11+ installed:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/GaryUWA/WA-Housing-Model-2021-analysis.git
    cd WA-Housing-Model-2021-analysis
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv .venv
    source .venv/scripts/activate # Windows
    # source .venv/bin/activate # macOS/Linux
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Data acquisition:**
    Raw data is not included in this repository. Download the following and place them in their folders:

    **A. Tabular data (`data/raw/`):**
    Download the **2021 Census GCP DataPack** for Western Australia (Suburbs and Localities) from the [ABS DataPacks portal](https://www.abs.gov.au/census/find-census-data/datapacks). The notebooks use these files:
    * `2021Census_G01_WA_SAL.csv`, `2021Census_G02_WA_SAL.csv`
    * `2021Census_G34_WA_SAL.csv`, `2021Census_G36_WA_SAL.csv`, `2021Census_G37_WA_SAL.csv`, `2021Census_G41_WA_SAL.csv`
    * `2021Census_G43_WA_SAL.csv`, `2021Census_G62_WA_SAL.csv`

    **B. Spatial data (`data/spatial/`):**
    Download the **ASGS Edition 3 SAL boundaries** from the [ABS Digital Boundary Files page](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3/jul2021-jun2026/access-and-downloads/digital-boundary-files#downloads-for-gda2020-digital-boundary-files).
    * Select **Suburbs and Localities - 2021 - Shapefile** (under the GDA2020 header).
    * Extract all files (`SAL_2021_AUST_GDA2020.shp`, `.shx`, `.dbf`, `.prj`, etc.) into `data/spatial/`.

5.  **Run the analysis:**
    Run the notebooks in numerical order. Notebook 01 creates `data/processed/wa_rent_suburbs_2021.gpkg`, which notebooks 02 and 03 use. Notebook 03 saves the model to `models/`.

## Model Export
Notebook 03 exports two files to `models/`:
* **`rent_model.joblib`:** the Random Forest, fitted on all 611 suburbs.
* **`model_info.json`:** describes the model:
  * the target and its units
  * the feature order the model expects
  * each feature's observed range
  * the cross-validation scores
  * the library versions used

The model is used by the **WA Housing Service (Flask API)** to provide predictions for the dashboard. Load it with the library versions listed in `model_info.json`.

## Version History
* **v2 (2026):** rebuilt as a rent model after finding target leakage and data-handling issues in v1. These included "not stated" Census categories counted as \$0 and missing data treated as zero.
* **v1 (2026):** housing stress index model, preserved under the tag [`v1-stress-index`](https://github.com/GaryUWA/WA-Housing-Model-2021-analysis/tree/v1-stress-index).

## Disclaimer
This project is for **educational and portfolio purposes only**. It uses official data from the [Australian Bureau of Statistics (ABS)](https://www.abs.gov.au/), but the analysis and predictions are independent and should not be used for real-estate investment, financial advice or policy decisions.

## Attribution & Licence
* **Code:** licensed under the [MIT License](./LICENSE).
* **Data:** Census data and boundaries © Australian Bureau of Statistics, used under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Author
* **Zain Zabidi** - Data Science Graduate (UWA)
