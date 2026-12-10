# Movie Recommendation System

> **Domain:** Recommendation System  
> **Tech Stack:** Python 3.10+, Flask, Jupyter Notebook, Jinja2, MarkupSafe, Werkzeug, numpy, scipy, nltk, scikit-learn, pandas

## Overview
Movie recommendation systems are designed to provide personalized movie suggestions to users, enhancing their entertainment experience by helping them discover movies tailored to their preferences. This project showcases the development of a Movie Recommendation System using various machine-learning models and techniques.

## Project Structure
```text
movie-recommendation-system/
├── .dvc/
├── .dvcignore
├── .gitignore
├── Artifacts/
├── Dockerfile
├── LICENSE
├── NoteBook_Experiments/
├── README.md
├── app.py
├── requirements.txt
├── static/
├── template.py
├── templates/
```

## Setup & Usage
### 1. Clone the Repository
```bash
git clone https://github.com/Abrarafick/machine-learning-projects.git
cd machine-learning-projects/movie-recommendation-system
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
jupyter notebook NoteBook_Experiments/Exploratory Data Analysis.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanMurapaka45/End-to-End-Movie-Recommendation-System).
