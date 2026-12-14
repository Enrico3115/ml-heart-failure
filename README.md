# Heart Failure Prediction — Machine Learning Classification

Machine Learning project focused on **binary classification** of heart disease/failure risk (`HeartDisease`) based on clinical and demographic patient indicators, using the [Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) available on Kaggle.

> **Disclaimer:** This project is strictly for educational and Data Science study purposes and should not be used for medical diagnosis or clinical decision-making.

## About the Dataset

- **Source:** [Kaggle — Heart Failure Prediction Dataset (`fedesoriano/heart-failure-prediction`)](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)
- **Data origin:** Combination of 5 public heart disease datasets (*Cleveland*, *Hungarian*, *Switzerland*, *Long Beach VA*, and *Stalog*), with duplicates removed.
- **Dimensions:** 918 records and 12 columns (11 predictor features and 1 target variable).

### Data Dictionary

| Column | Type | Description |
| --- | --- | --- |
| `Age` | Numerical | Patient's age (in years). |
| `Sex` | Categorical | Patient's sex (`M`: Male, `F`: Female). |
| `ChestPainType` | Categorical | Chest pain type (`TA`: Typical Angina, `ATA`: Atypical Angina, `NAP`: Non-Anginal Pain, `ASY`: Asymptomatic). |
| `RestingBP` | Numerical | Resting blood pressure (mm Hg). |
| `Cholesterol` | Numerical | Serum cholesterol (mg/dl). |
| `FastingBS` | Binary | Fasting blood sugar (`1`: > 120 mg/dl; `0`: otherwise). |
| `RestingECG` | Categorical | Resting electrocardiogram results (`Normal`, `ST`: ST-T wave abnormality, `LVH`: left ventricular hypertrophy). |
| `MaxHR` | Numerical | Maximum heart rate achieved (between 60 and 202). |
| `ExerciseAngina` | Categorical | Exercise-induced angina (`Y`: Yes, `N`: No). |
| `Oldpeak` | Numerical | ST depression induced by exercise relative to rest. |
| `ST_Slope` | Categorical | Slope of the peak exercise ST segment (`Up`: upsloping, `Flat`: flat, `Down`: downsloping). |
| `HeartDisease` *(target)* | Binary | Target class indicating the presence of heart disease (`1`: heart disease, `0`: normal). |

## Project Structure

```text
ml-heart-failure/
├── data/                               # Dataset downloaded from Kaggle (ignored by Git)
├── models/                             # Serialized trained models (.joblib, ignored by Git)
├── notebooks/
│   └── heart_failure_prediction.ipynb  # EDA, preprocessing, training, and evaluation
├── src/
│   ├── __init__.py
│   └── download_data.py                # Authentication and automated download via Kaggle API
├── .gitignore
├── README.md
└── requirements.txt
```

## Environment Setup

### 1. Create and activate the virtual environment

```bash
python -m venv venv
```

**Windows (PowerShell):**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Kaggle API credentials

Data loading uses `python-dotenv` and the official Kaggle API in `src/download_data.py`.

1. Log in to your Kaggle account, go to **Settings → API**, and generate an access token.
2. Create a `.env` file in the project root (this file is already listed in `.gitignore` to avoid exposing credentials):

```env
KAGGLE_API_TOKEN=your_kaggle_token_here
```

> If you use the legacy Kaggle credentials format, set `KAGGLE_USERNAME` and `KAGGLE_KEY` in the `.env` file.

## How to Run

1. With the virtual environment activated, launch JupyterLab (or open the notebook directly in VS Code by selecting the `venv` kernel):

```bash
jupyter lab
```

2. Open `notebooks/heart_failure_prediction.ipynb` and run the cells in order.
3. The `fetch_and_load_data` function (in `src/download_data.py`) authenticates with the Kaggle API, downloads `heart.csv` into the `data/` folder, and returns the `DataFrame` ready for analysis.

## Machine Learning Workflow

1. **Data Acquisition:** Automated dataset download via the Kaggle API.
2. **Exploratory Data Analysis (EDA):** Inspection of distributions, missing or inconsistent values (such as zeros in `Cholesterol` and `RestingBP`), correlations, and target class balance.
3. **Preprocessing:** Stratified train-test split, handling of inconsistencies, categorical variable encoding, and numerical feature scaling using `scikit-learn` pipelines.
4. **Modeling and Comparison:** Training and cross-validation of classification algorithms (such as Logistic Regression, Random Forest, Gradient Boosting, SVM, and KNN).
5. **Evaluation and Fine-Tuning:** Hyperparameter tuning and analysis of metrics suited to the clinical domain, focusing on **Recall** (minimizing false negatives), **Precision**, **F1-Score**, **ROC-AUC**, and the **Confusion Matrix**.
6. **Model Export:** Saving the trained pipeline in `models/` using `joblib`.

## Key Libraries

- **Acquisition and configuration:** `kaggle`, `python-dotenv`
- **Data manipulation and numerical analysis:** `pandas`, `numpy`, `scipy`
- **Visualization:** `matplotlib`, `seaborn`
- **Machine Learning and serialization:** `scikit-learn`, `joblib`
- **Interactive environment:** `jupyterlab`, `notebook`, `ipykernel`