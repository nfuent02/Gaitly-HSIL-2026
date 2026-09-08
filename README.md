# Gaitly — CIPN Gait Analysis Prototype

**Hackathon prototype developed during the Harvard University HSIL Hackathon 2026 in Madrid.**

Gaitly is a Flask web application that acquires gait data from a smartphone running **Phyphox**, extracts signal-derived features, applies a machine-learning classifier, and stores the resulting test summaries in a local SQLite database.

> **Scope:** this repository is a hackathon/research prototype. Its model outputs and derived metrics are not clinically validated and the application is not a medical device.

## System overview

```text
Smartphone IMU (Phyphox)
        ↓
Phyphox HTTP API
        ↓
Accelerometer + gyroscope buffers
        ↓
Signal preprocessing and feature extraction
        ↓
ML classifier
        ↓
Derived display metrics
        ↓
Flask dashboard + SQLite history
```

The application supports:

- live accelerometer and gyroscope acquisition through the **Phyphox HTTP API**;
- a guided walking-test workflow with a live signal preview;
- signal preprocessing and feature extraction;
- inference with the trained model stored in `model/cipn_final_model.pkl`;
- a dashboard for the latest model score, derived metrics, and previous tests;
- local persistence with SQLite.

## Machine-learning component

The hackathon model was built from the **CIPN and healthy cohorts** in the publicly available dataset:

[A Dataset of Clinical Gait Signals with Wearable Sensors from Healthy, Neurological and Orthopedic Cohorts](https://springernature.figshare.com/articles/dataset/A_Dataset_of_Clinical_Gait_Signals_with_Wearable_Sensors_from_Healthy_Neurological_and_Orthopedic_Cohorts/28806086?file=53704514)

The repository contains the serialized model together with the original training artefacts in `model/`. The live application processes smartphone IMU data in `src/` and constructs the feature vector used for inference.

## Tech stack

- **Backend:** Flask
- **Frontend:** Jinja templates, HTML/CSS, Chart.js
- **Database:** SQLite
- **ML / data:** NumPy, Pandas, SciPy, scikit-learn, XGBoost, Joblib
- **Device acquisition:** Phyphox HTTP API

## Repository structure

```text
.
├── app.py                  # Flask routes, authentication and persistence
├── init_db.py              # local SQLite schema initialization
├── model/
│   ├── cipn_final_model.pkl
│   ├── data_loader.py
│   ├── pipeline.py
│   ├── train_model.py
│   └── features_master.csv
├── src/
│   ├── bio_math.py         # signal processing and feature extraction
│   ├── clinical_metrics.py # derived display metrics
│   ├── create_features.py  # live-data feature-vector construction
│   └── predictor.py        # Phyphox acquisition and model inference
├── static/
├── templates/
├── requirements.txt
└── LICENSE
```

## Quickstart

### 1. Create an environment and install dependencies

```bash
git clone https://github.com/nfuent02/Gaitly-HSIL-2026.git
cd Gaitly-HSIL-2026

python -m venv .venv
```

Activate it and install the dependencies. On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
py -m pip install -r requirements.txt
```

On macOS/Linux:

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### 2. Initialize and run the application

```bash
python init_db.py
python app.py
```

On Windows, `py init_db.py` and `py app.py` can be used instead.

The landing page and account flow can be explored without a phone connection. Running a live gait test requires Phyphox.

### 3. Connect Phyphox

On the smartphone:

1. Open **Phyphox** and create an experiment.
2. Add the **Accelerometer** and **Gyroscope** sensors.
3. Enable **Remote Access**.
4. Enter the URL shown by Phyphox in the Gaitly test page.

The computer and smartphone must be able to reach each other over the network.

## Contributors

Original HSIL Hackathon team:

- [Noé Fuentes](https://github.com/nfuent02)
- [Ángel Valencia](https://github.com/angelvalen)
- [Manuel Muñoz](https://github.com/manfan1234)
- [Cristian Massardo](https://github.com/cvillanuevamassardo)

**My main contribution in the original hackathon was the machine-learning side of the project.** This repository is my maintained copy of the team project; the original commit history is preserved.

## License

MIT License. See [`LICENSE`](LICENSE).
