# Wine Quality Prediction

> **Domain:** Classification  
> **Tech Stack:** Python 3.10+, Streamlit, Flask, Jupyter Notebook, numpy, matplotlib, scikit-learn, seaborn

## Overview
An end-to-end Classification project implementing **Wine Quality Prediction** with reproducible setup and modular structure.

## Project Structure
```text
wine-quality-prediction/
├── .gitignore
├── Dockerfile
├── README.md
├── Raw_Data/
├── Wine_Quality_Prediction_Notebook.ipynb
├── app.py
├── model.pkl
├── requirements.txt
├── templates/
```

## Setup & Usage
### 1. Clone the Repository
```bash
git clone https://github.com/Abrarafick/machine-learning-projects.git
cd machine-learning-projects/wine-quality-prediction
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
streamlit run app.py
jupyter notebook Wine_Quality_Prediction_Notebook.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanMurapaka45/Wine-Quality-Prediction).
