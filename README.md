# ✈️ Airline Passenger Satisfaction – Exploratory Data Analysis

Final project for **Lab in Data Analysis (62010)**, Braude College of Engineering.

A comprehensive Exploratory Data Analysis (EDA) of an airline passenger satisfaction survey, covering data cleaning, transformation, visualization and statistical summarization in Python.

## Dataset

| | |
|---|---|
| **Name** | Airline Passenger Satisfaction |
| **Source** | [Kaggle – teejmahal20/airline-passenger-satisfaction](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction) |
| **Size** | 129,880 rows × 25 columns (`train.csv` + `test.csv`) |
| **Target** | `satisfaction` – *satisfied* / *neutral or dissatisfied* |

An airline passenger satisfaction survey including passenger and flight details, ratings of 14 services and flight delays, used to identify what drives satisfaction.

Full column descriptions and data-quality notes: [DATASET.md](DATASET.md).

## Research Questions

1. Which services have the strongest effect on passenger satisfaction?
2. Are Business class passengers more satisfied than Economy passengers?
3. Do flight delays lower satisfaction?
4. Is there a difference in satisfaction between business and personal travelers, and between loyal and disloyal customers?

## Repository Structure

```
├── data/
│   └── airline/
│       ├── train.csv        # 103,904 rows
│       └── test.csv         #  25,976 rows
├── DATASET.md               # dataset documentation
├── requirements.txt         # Python dependencies
└── README.md
```

The Jupyter Notebook will be added as the analysis progresses.

## How to Run

```bash
git clone <this-repo-url>
cd <repo-folder>
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## Project Steps

- [x] Dataset selection
- [ ] Data understanding
- [ ] Data cleaning and preparation
- [ ] Data transformation
- [ ] Data merging (train + test)
- [ ] Data exploration
- [ ] Data visualization
- [ ] Aggregation and grouping
- [ ] Insights and conclusion
- [ ] Presentation
