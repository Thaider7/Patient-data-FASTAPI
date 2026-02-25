# Patient Data FastAPI

A FastAPI-based application for managing patient records and predicting insurance premium categories using a machine learning model.

## Features

### Patient Management API (`main.py`)
- **CRUD Operations** for patient records stored in JSON
- **BMI Calculation** with automatic health verdict (Underweight, Normal, Obese)
- **Sort** patients by height, weight, or BMI
- Pydantic validation for all inputs

### Insurance Premium Predictor (`app.py`)
- ML-powered prediction endpoint using a trained model (`model.pkl`)
- Computes derived features: BMI, lifestyle risk, age group, and city tier
- Accepts user details and returns a predicted insurance premium category

### Streamlit Frontend (`frontend.py`)
- Interactive web UI for the insurance premium predictor
- Input fields for age, weight, height, income, smoking status, city, and occupation

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Welcome message |
| GET | `/about` | API description |
| GET | `/view` | View all patients |
| GET | `/patient/{patient_id}` | View a specific patient |
| GET | `/sort?sort_by=&order=` | Sort patients by field |
| POST | `/create` | Create a new patient |
| PUT | `/edit/{patient_id}` | Update a patient |
| DELETE | `/delete/{patient_id}` | Delete a patient |
| POST | `/predict` | Predict insurance premium category |

## Setup

```bash
# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install fastapi uvicorn pydantic pandas scikit-learn streamlit requests

# Run the Patient Management API
uvicorn main:app --reload

# Run the Insurance Predictor API
uvicorn app:app --reload --port 8000

# Run the Streamlit frontend
streamlit run frontend.py
```

## Tech Stack

- **FastAPI** - Web framework
- **Pydantic** - Data validation
- **Pandas** - Data processing
- **Scikit-learn** - ML model
- **Streamlit** - Frontend UI
