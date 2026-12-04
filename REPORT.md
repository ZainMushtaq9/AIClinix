# AIClinix — Multi-Disease Detection using Python Flask — Report

## 1. Title

AIClinix — Multi-Disease Detection using Python Flask. A BS Information
Technology final-year thesis project (Bahauddin Zakariya University, Multan,
session 2020–2024) that predicts six diseases from patient data and medical
images through a Flask web application.

## 2. Abstract

AIClinix is a web application that puts six disease-prediction models behind
one Flask interface: pneumonia from chest X-ray images (CNN), stroke
(Logistic Regression / Gradient Boosting), liver disease (Random Forest),
kidney disease (SVM / Random Forest), diabetes (Decision Tree) and heart
disease (XGBoost), all from patient-entered data or an uploaded X-ray. The
system adds patient management around the models — user signup/signin,
patient and provider dashboards, diagnostic reports, patient feedback and
health-education blogs — with authenticated, encrypted patient records. The
documentation (Chapter 5) reports held-out accuracy for two of the six
models only: pneumonia 92% and stroke 88%. No held-out accuracy is reported
for liver disease, kidney disease, diabetes or heart disease, and none is
claimed here. The project is a student thesis, not a peer-reviewed
publication and not a clinical device; predictions are decision support only.

## 3. Gap

The thesis (Chapter 1) frames the gap as the distance between traditional
healthcare processes and state-of-the-art AI: diagnosis still depends on
manual record-keeping and single-purpose tools, data-entry mistakes and the
inability to process large datasets limit diagnostic accuracy, and specialist
care is hard to reach in remote and underserved areas. What was missing was
one accessible system that brings several disease models together — image
and tabular inputs, real-time predictions, patient records and provider
workflows — instead of a separate tool per disease, and that a patient or a
small clinic can actually use through a web browser. AIClinix was built to
fill that gap: six models, one Flask application, real-time predictions with
confidence scores, and the surrounding patient-management features.

## 4. Innovation

Per the thesis (§1.1.9, "Innovation and Value Addition"), the innovations are
AI-integrated workflows, secure data handling and predictive analytics in one
scalable web solution. Concretely, versus a standalone model script, AIClinix
adds: (a) six disease models served through one application instead of six
separate tools; (b) predictions in real time through the web interface, with
a confidence score shown alongside each result; (c) the clinical workflow
around the predictions — authentication, patient/provider dashboards,
diagnostic reports stored in the Predictions table, feedback and
health-education blogs; (d) secure handling throughout (PBKDF2 password
hashing, Flask secret-key sessions, encrypted storage). The system was
designed to scale: more models, more users, and later integration with
wearable devices and electronic health records (§1.1.1, §1.1.6).

## 5. Methodology

Each model runs behind a Flask endpoint: the user enters data (or uploads an
X-ray), the input is validated and preprocessed, the model returns a
prediction with a confidence score, and the result is stored in the
Predictions table.

| Disease | Model | Input |
| --- | --- | --- |
| Pneumonia | Convolutional Neural Network (CNN) | Chest X-ray image |
| Stroke | Logistic Regression / Gradient Boosting | Blood pressure, cholesterol, smoking history |
| Liver disease | Random Forest | Blood test results (ALT, AST, bilirubin) |
| Kidney disease | Support Vector Machine (SVM) / Random Forest | Creatinine, blood urea nitrogen, GFR |
| Diabetes | Decision Tree | Glucose level, BMI, insulin, age |
| Heart disease | XGBoost | Blood pressure, cholesterol, ECG results |

The application stack is Python (Flask) for the backend and RESTful API
endpoints, SQLite for the database (protected `instance/` directory),
TensorFlow, PyTorch and Scikit-learn for the models, and HTML/CSS/JavaScript
for the frontend. Testing followed the documentation (Chapter 4.3): unit
testing of individual functions (input validation, image preprocessing,
including invalid and edge-case inputs); integration testing across the user
interface, database and AI models; user acceptance testing with doctors and
patients; and security testing of authentication and data encryption. The
full system analysis, design (model workflows, database schema),
implementation, testing and results are in `AIClinix_Documentation.pdf`.

## 6. Dataset

The documentation does not name the training datasets, their sources or
their sizes for any of the six models, so none are stated here. What is
documented is the input each model expects (Section 5 table): a chest X-ray
image for pneumonia; blood pressure, cholesterol and smoking history for
stroke; blood-test results (ALT, AST, bilirubin) for liver disease;
creatinine, blood urea nitrogen and GFR for kidney disease; glucose level,
BMI, insulin and age for diabetes; and blood pressure, cholesterol and ECG
results for heart disease. The thesis records data variability as a
challenge it had to handle — differences in medical imaging formats and
inconsistent lab reports — addressed with a preprocessing pipeline that
standardises data input (§5.2.1). Any dataset claim would need the training
data or a fresh documented run; the trained models (`.pkl` / `.sav`) are in
this repository, but the training notebooks are lost (not with either author
and not in the Drive website-code file), so the models cannot be retrained
from this repository as it stands.

## 7. Results

The project documentation (Chapter 5) reports these accuracies:

| Disease | Reported accuracy |
| --- | --- |
| Pneumonia detection | 92% |
| Stroke prediction | 88% |

No held-out accuracy is reported in the documentation for liver disease,
kidney disease, diabetes, or heart disease, so no accuracy is claimed for
them here. Any accuracy figure for those four models would need a fresh
held-out run. The thesis summary of achievements (§5.1) reports the same two
figures and no others. Example confidence percentages shown in the thesis
interface mock-ups (e.g. 94%, 95%) are display examples, not measured
accuracies, and are not cited as results anywhere in this report.

## 8. Validation

Validation is documented as testing types, not as cross-validation numbers:
per the documentation (Chapter 4.3), unit testing of individual functions
(including invalid and edge-case inputs), integration testing across the user
interface, database and AI models, user acceptance testing with doctors and
patients, and security testing of authentication and data encryption. No
cross-validation scores, no train/test split sizes and no confusion matrices
are reported in the documentation for any model, so no validation numbers
are stated here. The honest reading is therefore narrow: two accuracies
(92% pneumonia, 88% stroke) are documented, four models have no documented
held-out accuracy at all, and the system as a whole was tested as a working
web application rather than validated as a clinical device. The documented
limits (§5.2, and Section 10 below) are part of the validation picture, not
an afterthought: the pneumonia model can struggle with poor-quality or
corrupted X-ray images, and lab-result formats vary between medical centres.

## 9. Final prediction demo

There is no standalone prediction-demo artefact (no demo notebook or demo
script) in this repository, so none is claimed. The live demonstration of a
prediction is the application itself: enter patient data (or upload a chest
X-ray), and the Flask endpoint returns the model's prediction with a
confidence score, stored in the Predictions table (Section 5). That is the
only prediction path documented in the thesis.

## 10. Future plan

From the thesis (§5.3 Future Work and §1.1.6 Future Expansions), in the
authors' own terms: (1) enhancing model capabilities — extend the models to
detect more diseases (e.g. cancer, mental-health conditions and rare genetic
disorders) and improve the existing models with larger and more diverse
datasets; (2) expanding deployment — a mobile-friendly web version for
smartphones and tablets, offline use for low-connectivity areas, wearable
device integration for real-time monitoring and alerts, multi-language
support, and mobile applications. The first step this report adds, from its
own Section 7 gap: a fresh held-out run for the four models with no
documented accuracy (liver, kidney, diabetes, heart) before any accuracy is
claimed for them.

## 11. References

- `AIClinix_Documentation.pdf` in this repository — the full thesis
  documentation: system analysis, design (model workflows, database schema),
  implementation, testing (Chapter 4.3) and results (Chapter 5). All
  accuracy figures in this report come from Chapter 5; all future-work
  items from §5.3 and §1.1.6.
- Repository files: `app.py` and `website/` (Flask application code),
  trained models (`.pkl` / `.sav`), `README.md`.

## 12. Reproducibility

See the full setup in `AIClinix_Documentation.pdf`. In short: install the
Python dependencies, configure the Flask app, and run the Flask server; the
models load from the application and predictions are served through the web
interface. What can be reproduced from this repository: running the Flask
application with the shipped trained models. What cannot be reproduced from
this repository: retraining the models — the training notebooks (`.ipynb`)
are lost (confirmed with both authors; not in the Drive website-code file),
so the training code and the training datasets are not available here. The
methodology as documented is in the thesis PDF, and the trained models are
in the repository.
