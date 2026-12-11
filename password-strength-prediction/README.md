# Password Strength Prediction

> **Domain:** Classification  
> **Tech Stack:** Python 3.10+, Jupyter Notebook

## Overview
This is a Python code for building a machine learning model to predict the strength of passwords based on their character-level features. The model is trained on a dataset of passwords labeled as weak, medium, or strong and uses logistic regression and gradient boosting algorithms for classification.

## Project Structure
```text
password-strength-prediction/
├── .gitignore
├── Checking Password Strength.ipynb
├── LICENSE
├── Password Strength.csv
├── README.md
```

## Setup & Usage
### 1. Clone the Repository
```bash
git clone https://github.com/Abrarafick/machine-learning-projects.git
cd machine-learning-projects/password-strength-prediction
```

### 2. Create a Virtual Environment & Install Dependencies
```bash
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
# source .venv/bin/activate
```

### Run the Project
```bash
jupyter notebook Checking Password Strength.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanMurapaka45/Checking-Password-Strength-using-Machine-Learning).
