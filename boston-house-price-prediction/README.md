# Boston House Price Prediction

> **Domain:** Regression  
> **Tech Stack:** Python 3.10+, Flask, Jupyter Notebook, pandas, numpy, matplotlib, scikit-learn, catboost, gunicorn

## Overview
This project aims to develop a machine learning model that accurately predicts housing prices using the Boston Housing dataset. By analyzing various features of houses, such as crime rate, number of rooms, and accessibility to highways, the model provides valuable insights for potential buyers or sellers in estimating housing prices. The project utilizes the powerful CatBoostRegressor algorithm for optimal performance and incorporates techniques like data preprocessing, exploratory data analysis, and model training. The trained model can be used as a tool to make informed decisions in the real estate market.

## Project Structure
```text
boston-house-price-prediction/
├── .gitignore
├── .ipynb_checkpoints/
├── Boston House Price Prediction.ipynb
├── LICENSE
├── Output/
├── Procfile
├── README.md
├── app.py
├── catboost_info/
├── housepred.pkl
├── netlify.toml
├── requirements.txt
├── scaler.pkl
├── templates/
```

## Setup & Usage
### 1. Clone the Repository
```bash
git clone https://github.com/Abrarafick/machine-learning-projects.git
cd machine-learning-projects/boston-house-price-prediction
```

### 2. Create a Virtual Environment & Install Dependencies
```bash
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
```

### Run the Project
```bash
python app.py
jupyter notebook .ipynb_checkpoints/Boston House Price Prediction-checkpoint.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanMurapaka45/House-Price-Prediction).
