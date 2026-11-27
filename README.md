## Features
- 12 inputs: age, gender, country, academic level, platform, purpose, screen time, unlocks, study/sleep/physical activity hours, stress level
- ML model se 0–10 score + band (strained / balanced / strong)
- Gauge UI, form validation, error handling
- FastAPI backend, deployed on Render

## Tech Stack
| Part | Tools |
|---|---|
| ML | Python, pandas, scikit-learn, joblib |
| Backend | FastAPI, Pydantic, Uvicorn |
| Frontend | HTML, CSS, vanilla JavaScript |

## Project Structure
```
├── main.py                 # FastAPI app (/predict endpoint)
├── Mental_Health_Model.pkl # Trained model
├── ML_Project.ipynb        # EDA + model training
├── Student_Social_Media_And_Mental_Health_Impact.csv  # Dataset
├── index.html / style.css / script.js   # Frontend
└── requirements.txt
```

## Run Locally
```bash
git clone <repo-url>
cd <repo-folder>
pip install -r requirements.txt
uvicorn main:app --reload
```
Phir `index.html` browser me khol (`script.js` me `API_BASE` local URL pe set kar).

## API
**POST** `/predict`
```json
{
  "age": 21, "gender": "Male", "country": "India",
  "academic_level": "Undergraduate", "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment", "avg_daily_usage_hours": 5.5,
  "daily_unlocks": 80, "study_hours": 4, "physical_activity_hours": 1,
  "sleep_hours_per_night": 6.5, "stress_level": "High"
}
```
**Response:** `{ "predicted_mental_health_score": 6.42 }`

## Model
- Algorithm: [e.g. Random Forest / Linear Regression, notebook se dekh]
- Metrics: [R² / MAE]
- Dataset: Student Social Media & Mental Health Impact (CSV)
