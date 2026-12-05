# Airbnb Price Prediction

> **Domain:** Classification  
> **Tech Stack:** Python 3.10+, Flask, Jupyter Notebook, numpy, pandas, scikit-learn, pillow, catboost, dvc, xgboost

## Overview
In today's fast-paced world, the way we travel and seek accommodations has undergone a remarkable transformation, thanks to platforms like Airbnb. This dynamic marketplace has empowered property owners and travellers, offering a diverse range of lodging options. However, one enduring challenge is setting the right price for a listing. Hosts aspire to optimize their earnings while ensuring competitive pricing, while guests seek value for their money. Balancing these interests can be intricate, and that's where the motivation for Airbnb price prediction comes in.

## Project Structure
```text
airbnb-price-prediction/
├── .github/
├── .gitignore
├── AirbnbPricePrediction.egg-info/
├── Artifacts/
├── Dockerfile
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
cd machine-learning-projects/airbnb-price-prediction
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

### 3. Extract Compressed Dataset Files
Large CSV files are gzip-compressed to keep the repository lightweight. Decompress them before running:
```bash
gzip -d Artifacts/raw_data.csv.gz
gzip -d Artifacts/train_data.csv.gz
gzip -d Notebook_Experiments/Data/Airbnb_Data.csv.gz
```

### Run the Project
```bash
python app.py
jupyter notebook Notebook_Experiments/Airbnb_Price_Prediction.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanMurapaka45/End-to-End-Airbnb-Price-Prediction).
