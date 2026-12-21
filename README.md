# AI Crop Recommendation System

A Flask web application that recommends crops from soil nutrient and weather measurements. It shows the top three predictions, confidence scores, and a SHAP-based explanation of the selected prediction. The interface supports English and Telugu.

## Features

- Predicts a crop from nitrogen (N), phosphorus (P), potassium (K), temperature, humidity, soil pH, and rainfall.
- Displays the three highest-scoring crop predictions.
- Uses SHAP to visualize feature contributions and provide a text explanation.
- Offers English and Telugu interface text.
- Includes a training script that compares Decision Tree, Random Forest, and XGBoost classifiers.

## Project files

| File or directory | Purpose |
| --- | --- |
| `app.py` | Flask routes, prediction logic, and SHAP explanations |
| `train_model.py` | Trains and evaluates candidate classifiers |
| `crop_dataset.csv` | Dataset used for training; includes a `label` column |
| `model.pkl` | Saved trained classifier used by the app |
| `label_encoder.pkl` | Saved crop-label encoder |
| `templates/` | Flask HTML templates |
| `static/` | Stylesheets and generated SHAP plot |

## Requirements

- Python 3
- Flask
- NumPy
- Matplotlib
- SHAP
- pandas
- scikit-learn
- XGBoost

The saved `.pkl` files were created with Python machine-learning libraries. Their loading may depend on compatible library versions; this project does not currently pin dependency versions in a requirements file.

## Run the application

From the project directory, create and activate a virtual environment, then install the dependencies:

```powershell
cd D:\crs\CRS_project
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install Flask numpy matplotlib shap pandas scikit-learn xgboost
```

Start the Flask development server:

```powershell
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser. Enter the measurements and select English or Telugu to view a prediction.

> The app currently runs with Flask debug mode enabled. Use it for local development only; disable debug mode before deploying the application.

## Retrain the model

To compare the candidate classifiers and regenerate the saved model files, run:

```powershell
python train_model.py
```

The script reads `crop_dataset.csv`, uses an 80/20 train-test split, reports accuracy, weighted precision, weighted recall, and weighted F1 score, then saves the classifier with the highest accuracy to `model.pkl` and its label encoder to `label_encoder.pkl`. Running it replaces those existing model files.

## Input fields

The prediction form expects these numeric inputs:

| Field | Dataset column | Unit shown in the app |
| --- | --- | --- |
| Nitrogen | `N` | Not specified |
| Phosphorus | `P` | Not specified |
| Potassium | `K` | Not specified |
| Temperature | `temperature` | °C |
| Humidity | `humidity` | % |
| Soil pH | `ph` | pH |
| Rainfall | `rainfall` | mm |

Predictions reflect patterns learned from the supplied dataset and should be treated as decision support, not a guarantee of crop suitability.
