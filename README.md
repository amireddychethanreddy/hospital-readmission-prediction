#  Hospital Readmission Risk Prediction & Clinical Decision Support System

A full-stack clinical decision support web application built to predict 30-day hospital readmission risk for diabetic patients, provide personalized post-discharge care guidance, and recommend appropriate specialists.

---

##  Key Features

- **30-Day Readmission Risk Prediction:** Evaluates patient clinical profiles, lab metrics, and hospital stay history to classify readmission risk.
- **Leakage-Free Machine Learning Pipeline:** Trained and benchmarked multiple classification models (Logistic Regression, Decision Tree, and Random Forest) using `StratifiedGroupKFold` cross-validation grouped by patient ID to prevent patient-level data leakage.
- **Personalized Clinical Guidance:** Generates tailored post-discharge care suggestions, interpretable risk factor breakdowns, and automated doctor recommendations.
- **Patient Re-Analysis & History Tracking:** Stores historical assessments in MySQL so clinicians can review prior evaluations and run updated re-analyses.
- **Device-Based Authentication:** Secures clinical workflows with device registration and password verification.

---

##  Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API** | Python, FastAPI, Uvicorn, Pydantic |
| **Machine Learning** | scikit-learn, pandas, NumPy |
| **Database** | MySQL |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |

---

##  Project Structure

```text
hospital-readmission-prediction/
├── backend/
│   ├── routes/
│   │   └── predict.py          # Prediction and analysis API endpoints
│   ├── schemas/
│   │   └── patient.py          # Pydantic request/response models
│   ├── services/
│   │   └── prediction.py       # ML inference and risk scoring logic
│   ├── app.py                  # FastAPI application entry point
│   ├── database.py             # MySQL database connection & queries
│   ├── doctor_reco.py          # Specialist recommendation engine
│   └── requirements.txt        # Python dependencies
├── frontend/
│   ├── assets/                 # UI illustrations and visual assets
│   ├── css/
│   │   └── style.css           # Application styling
│   ├── js/                     # Client-side API integration & interactivity
│   ├── index.html              # Landing page
│   ├── predict.html            # Patient risk assessment form
│   ├── analysis-result.html    # Risk breakdown & care recommendations
│   ├── new-analysis.html       # Follow-up patient re-analysis
│   ├── understand.html         # Clinical factor explanations
│   ├── device-registration.html
│   ├── password-verify.html
│   └── about.html
├── docs/
│   └── Project Requirements.pdf
└── README.md
