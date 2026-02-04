# DSBA Python Project: Human & Gender Development Analysis

## Project Overview
Exploratory data analysis (EDA) of development indicators with a focus on human development and gender-related metrics.  
The project includes data cleaning, feature exploration, and interactive visualizations.

## Data
The notebook uses the following CSV files:
- `human_development.csv`
- `gender_development.csv`
- `gender_inequality.csv`

Datasets are not included in this repository.
They can be downloaded from UNDP Human Development Data Center.

## Analysis Overview
- Data cleaning (dropping / handling missing and inconsistent values)
- Descriptive statistics and exploratory analysis
- Interactive plots with Plotly
- Visual comparison of indicators across countries/regions (depending on the dataset content)

## Visualizations
The project uses:
- Plotly Express / Graph Objects for interactive charts
- Matplotlib for additional plotting (if needed)

## Tech Stack
- Python
- Pandas, NumPy
- Plotly
- Matplotlib



## How to Run

### 1) Clone repository
```bash
git clone https://github.com/ekaterinassss/dsba_2023-24_project_python.git
cd dsba_2023-24_project_python
```

### 2) Create virtual environment
```bash
python -m venv .venv
source .venv/bin/activate  # macOS/Linux
# .venv\Scripts\activate   # Windows
```

### 3) Install dependencies
```bash
pip install -U pip
pip install -r requirements.txt
```

### 4) Launch notebook
```bash
jupyter lab
```



