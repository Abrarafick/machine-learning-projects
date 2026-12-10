# Heart Disease Prediction

> **Domain:** Classification  
> **Tech Stack:** Python 3.10+, Flask, Jupyter Notebook, pandas, numpy, scikit-learn, seaborn, ipykernel, matplotlib, dvc, catboost

## Overview
- LinkedIn [Hema Kalyan Murapaka](https://www.linkedin.com/in/hemakalyan) - Medium [KalyanMurapaka274](https://medium.com/@kalyanmurapaka274) Heart disease prediction is a crucial aspect of preventive healthcare that involves the comprehensive analysis of diverse data points to evaluate an individual's susceptibility to cardiovascular diseases. This process integrates demographic details like age and gender with critical clinical information, including medical and family histories, lifestyle choices, and existing health conditions such as hypertension or diabetes. By examining biomarkers like blood pressure, cholesterol levels, and blood sugar, alongside results from medical tests and imaging studies, predictive models can identify patterns and trends indicative of potential heart issues. Machine learning algorithms play a pivotal role in processing this information, helping stratify individuals into risk categories. The ultimate goal is to enable timely interventions and personalized preventive strategies, empowering individuals to make lifestyle adjustments that can mitigate the risk of heart-related events like heart attacks or strokes. Continuous monitoring and updating of predictive models ensure ongoing accuracy and effectiveness in supporting proactive heart health management.

## Project Structure
```text
heart-disease-prediction/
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
├── mlruns/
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
cd machine-learning-projects/heart-disease-prediction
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
jupyter notebook Notebook_Experiments/Exploratory_Data_Analysis.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanMurapaka45/Heart-Disease-Prediction).
