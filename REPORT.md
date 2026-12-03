# AIClinix — Multi-Disease Detection using Python Flask — Report

## Project

AIClinix is a BSc Information Technology final-year thesis project that predicts
multiple diseases from patient data and medical images through a Flask web
application, with patient management and communication features.

- **Authors:** Sarim Javed (LEC-IT-20-15) and Muhammad Zain Mushtaq (LEC-IT-20-41)
- **Programme:** BS Information Technology, Department of Information Technology,
  Bahauddin Zakariya University, Multan, Pakistan. Session 2020–2024.
- **Status:** BSc final-year thesis project, not a peer-reviewed publication.
- **Full documentation:** `AIClinix_Documentation.pdf` in this repository — system
  analysis, design (model workflows, database schema), implementation, testing,
  and results.

## What the system does

- Disease prediction for six conditions from patient data and medical images.
- Web application: user signup/signin, dashboards for patients and healthcare
  providers, diagnostic reports, patient feedback, and health-education blogs.
- Secure patient record handling with user authentication.

## Models

| Disease | Model | Input |
| --- | --- | --- |
| Pneumonia | Convolutional Neural Network (CNN) | Chest X-ray image |
| Stroke | Logistic Regression / Gradient Boosting | Blood pressure, cholesterol, smoking history |
| Liver disease | Random Forest | Blood test results (ALT, AST, bilirubin) |
| Kidney disease | Support Vector Machine (SVM) / Random Forest | Creatinine, blood urea nitrogen, GFR |
| Diabetes | Decision Tree | Glucose level, BMI, insulin, age |
| Heart disease | XGBoost | Blood pressure, cholesterol, ECG results |

Each model runs behind a Flask endpoint: the user enters data (or uploads an
X-ray), the input is validated and preprocessed, the model returns a prediction
with a confidence score, and the result is stored in the Predictions table.

## Verified results

The project documentation (Chapter 5) reports these accuracies:

| Disease | Reported accuracy |
| --- | --- |
| Pneumonia detection | 92% |
| Stroke prediction | 88% |

No held-out accuracy is reported in the documentation for liver disease, kidney
disease, diabetes, or heart disease, so no accuracy is claimed for them here.
Any accuracy figure for those four models would need a fresh held-out run.

## Testing

Per the documentation (Chapter 4.3): unit testing of individual functions
(input validation, image preprocessing, including invalid and edge-case inputs);
integration testing across the user interface, database, and AI models; user
acceptance testing with doctors and patients; and security testing of
authentication and data encryption.

## Tech stack

- Python (Flask) — backend and RESTful API endpoints
- SQLite — database (protected `instance/` directory)
- TensorFlow, PyTorch, Scikit-learn — AI models
- HTML/CSS/JavaScript — frontend
- Security: PBKDF2 password hashing, Flask secret-key sessions

## How to run

See the full setup in `AIClinix_Documentation.pdf`. In short: install the
Python dependencies, configure the Flask app, and run the Flask server; the
models load from the application and predictions are served through the web
interface.

## Limitations

- The system is a student thesis project, not a clinical device; predictions
  are decision support only and are not a medical diagnosis.
- Model results for four of the six diseases have no held-out accuracy reported
  in the documentation.
- The pneumonia model can struggle with poor-quality or corrupted X-ray images,
  and lab-result formats vary between medical centres.
