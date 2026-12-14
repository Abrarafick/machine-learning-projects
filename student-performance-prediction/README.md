# Student Performance Prediction

> **Domain:** Regression  
> **Tech Stack:** Python 3.10+, Flask, Jupyter Notebook, pandas, numpy, seaborn, matplotlib, scikit-learn, catboost, xgboost, dill

## Overview
The primary objective of this project is to develop a predictive model that can forecast the performance of students in their academic projects. The model aims to help educators and institutions identify students who may need additional support or intervention early in the project development process, ultimately enhancing overall student success.

## Project Structure
```text
student-performance-prediction/
├── .github/
├── .gitignore
├── Artifacts/
├── Dockerfile
├── LICENSE
├── Notebook_Experiments/
├── README.md
├── app.py
├── catboost_info/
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
cd machine-learning-projects/student-performance-prediction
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
jupyter notebook Notebook_Experiments/Exploratoey_Data_Analysis.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanMurapaka45/Student-Perfomance-Prediction).
