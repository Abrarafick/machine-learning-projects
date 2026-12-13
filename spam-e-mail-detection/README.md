# Spam E-Mail Detection

> **Domain:** Classification  
> **Tech Stack:** Python 3.10+, Streamlit, FastAPI, Jupyter Notebook, uvicorn, python-multipart, pandas, beautifulsoup4, scikit-learn, pydantic

## Overview
A production-grade machine learning system designed to robustly classify emails as "Spam" or "Ham" (legitimate). This project features a modular pipeline architecture for training and inference, integrated with a modern Streamlit user interface for easy interaction.

## Project Structure
```text
spam-e-mail-detection/
├── .gitignore
├── .python-version
├── Notebook Experiments/
├── README.md
├── app.py
├── data/
├── outputs/
├── pyproject.toml
├── requirements.txt
├── src/
├── uv.lock
```

## Setup & Usage
### 1. Clone the Repository
```bash
git clone https://github.com/Abrarafick/machine-learning-projects.git
cd machine-learning-projects/spam-e-mail-detection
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
jupyter notebook Notebook Experiments/Spam Email Detection.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanMurapaka45/Spam-Email-Detection).
