# Flight Fare Prediction

> **Domain:** Regression  
> **Tech Stack:** Python 3.10+, Flask, Jupyter Notebook, pandas, numpy, scikit-learn, seaborn, ipykernel, matplotlib, dvc, mlflow

## Overview
- LinkedIn [Hema Kalyan Murapaka](https://www.linkedin.com/in/hemakalyan/) - Medium [KalyanMurapaka274](https://medium.com/@kalyanmurapaka274) Welcome to the Flight Fare Prediction App! This project aims to provide users with a tool to predict flight fares based on various parameters, allowing them to make informed decisions when booking air travel. The app utilizes machine learning algorithms trained on historical flight data to estimate future fares. Users can input details such as departure and arrival locations, date, and airline preferences to receive an estimated fare for their desired flight. Whether you're a frequent traveller or planning your next vacation, this app is designed to make the flight booking process more transparent and efficient. Feel free to explore, contribute, and enhance the functionality of this Flight Fare Prediction App!

## Project Structure
```text
flight-fare-prediction/
├── .dvc/
├── .dvcignore
├── .github/
├── .gitignore
├── Artifacts/
├── Dockerfile
├── FlightPricePrediction.egg-info/
├── LICENSE
├── Notebook_Experiments/
├── README.md
├── app.py
├── dvc.lock
├── dvc.yaml
├── logs/
├── mlruns/
├── requirements.txt
├── setup.py
├── src/
├── static/
├── template.py
```

## Setup & Usage
### 1. Clone the Repository
```bash
git clone https://github.com/Abrarafick/machine-learning-projects.git
cd machine-learning-projects/flight-fare-prediction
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
jupyter notebook Notebook_Experiments/.ipynb_checkpoints/Model_Trainer-checkpoint.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanMurapaka45/Flight-Fare-Prediction).
