# Forest Fire Weather Index Prediction

An end-to-end machine learning project that predicts the Fire
Weather Index (FWI) using meteorological and environmental data,
integrated with a Flask-based web application.

## Key Features

- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering and standardization
- Regression model training and evaluation
- Ridge Regression for FWI prediction
- Model serialization using Pickle
- Flask-based web application for real-time inference

## Tech Stack

- Python
- NumPy, Pandas
- Matplotlib, Seaborn
- Scikit-learn
- Flask, HTML
- Jupyter Notebook

## Project Workflow

Data Collection → Data Cleaning → EDA → Feature Engineering
→ Model Training → Model Evaluation → Flask Integration

## Project Structure

```text
testforestfire/
├── models/
│   ├── ridge.pkl
│   └── scaler.pkl
├── notebooks/
│   ├── data_cleaning_EDA.ipynb
│   └── model_training.ipynb
├── templates/
│   ├── index.html
│   └── home.html
├── application.py
├── requirements.txt
└── README.md
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/abhisheksakhare1000/testforestfire.git
cd testforestfire
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the Flask application:

```bash
python application.py
```

Open http://localhost:5000 in your browser.
