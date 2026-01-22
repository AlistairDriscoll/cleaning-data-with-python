# Cleaning US Census Data

This repository contains a Jupyter Notebook that demonstrates how to clean and visualise demographic data from a US Census dataset using **pandas** and **matplotlib**.

The notebook walks through:
- Cleaning string-based percentage columns (removing `%` and converting to floats)
- Plotting histograms of demographic percentages for each race group
- Creating per-state bar charts showing the racial composition of each US state

## 🧠 What the notebook contains

- Data loading and inspection
- Cleaning non-numeric columns (e.g., stripping `%` characters)
- Converting cleaned fields to numeric types for plotting
- Visualising distributions with histograms
- Plotting race breakdowns per state

Each step in the notebook includes code and outputs to help explain the data cleaning and visualisation process.

## 📁 Files in this repo

- `Cleaning US Census Data.ipynb` — the main Jupyter Notebook with full code and plots

## 📦 Dependencies

Make sure you have the following installed:

- Python 3.x
- pandas
- matplotlib
- jupyter

You can install these with:

```bash
pip install pandas matplotlib jupyter
```

## How to run

### 1. Clone the repo:

```bash
git clone https://github.com/AlistairDriscoll/cleaning-data-with-python.git
cd cleaning-data-with-python
```
### 2. Open jupyter notebook:

```bash
jupyter notebook
```

This notebook assumes you already have Python and Jupyter installed and working.
