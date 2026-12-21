## Dataset

Due to the large file size, the datasets are not included in this GitHub repository.

Please download the datasets manually from the link below:
* **Download Link:** 
Sephora Dataset: kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews

### Setup
After downloading, extract (if zipped) and place the dataset files in your project directory (e.g., `data/`) before running the code

## Data Collection, Cleaning, Preprocessing & Exploratory Data Analysis

All major data preparation and exploratory analysis stages of this project are implemented in a single Jupyter Notebook.

The notebook covers the following stages:

1. **Data Collection:** Loading the Amazon Beauty and Personal Care and Sephora datasets.
2. **Data Cleaning:** Inspecting data structures, handling missing values, removing duplicates, correcting data types, validating values and identifying outliers.
3. **Data Preprocessing:** Standardising review text, performing NLP preprocessing, generating text-based features and preparing the datasets for analysis.
4. **Exploratory Data Analysis (EDA):** Performing univariate, bivariate and multivariate analysis using statistical summaries and visualisations.
5. **Statistical Analysis:** Exploring correlations, distributions and group differences using statistical methods from SciPy.
6. **Feature Engineering:** Creating additional numerical, categorical, temporal, behavioural and text-based features to support future predictive modelling.

### Notebook

All the above steps, including the Python code, visualisations and analysis, are available in the Jupyter Notebook:

`data.ipynb`