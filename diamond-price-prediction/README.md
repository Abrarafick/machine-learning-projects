# Diamond Price Prediction

> **Domain:** Regression  
> **Tech Stack:** Python 3.10+, Flask, Jupyter Notebook, pandas, numpy, scikit-learn, seaborn, ipykernel, matplotlib, dvc, mlflow

## Overview
- [LinkedIn](https://www.linkedin.com/in/hemakalyan) - [Medium](https://medium.com/@kalyanmurapaka274) The Diamond Price Prediction project is an end-to-end machine learning initiative designed to forecast the prices of diamonds. Diamonds are highly valuable gemstones, and their prices can vary significantly based on various factors. This project aims to leverage machine learning techniques to provide accurate predictions of diamond prices, thereby offering valuable insights to both buyers and sellers in the diamond market.

## Project Structure
```text
diamond-price-prediction/
├── .dvc/
├── .dvcignore
├── .github/
├── .gitignore
├── Artifacts/
├── Dockerfile
├── LICENSE
├── Notebook_Experiments/
├── README.md
├── app.py
├── dvc.lock
├── dvc.yaml
├── requirements.txt
├── setup.py
├── src/
├── static/
├── template.py
├── templates/
```

## Setup & Usage
### 1. Clone the Repository
```bash
git clone https://github.com/Abrarafick/machine-learning-projects.git
cd machine-learning-projects/diamond-price-prediction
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
jupyter notebook Notebook_Experiments/1. Exploratory Data Analysis.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanM45/Diamond-Price-Prediction).
