# 🏠 House Price Predictor

A Streamlit web app that predicts house prices across Indian cities using machine learning. It trains and compares three regression models (Linear Regression, Random Forest, Gradient Boosting), automatically picks the best performer, and lets users search for houses within a budget or compare average prices between two cities.

## Live Demo
https://house-price-predictor-v.streamlit.app

## ✨ Features

- **Multi-model training** — Linear Regression, Random Forest, and Gradient Boosting are trained and evaluated using R² score, with the best model auto-selected for predictions.
- **Budget-based house search** — Select a city and budget to get a filtered list of matching localities with predicted prices.
- **City comparison tool** — Compare average prices for a given BHK configuration between two cities, visualized with a bar chart.
- **Model performance dashboard** — Sidebar shows R² scores for all models plus a line chart comparing their accuracy.

## 🛠️ Tech Stack

- **Python**
- **Streamlit** — web app framework
- **scikit-learn** — Linear Regression, Random Forest, Gradient Boosting, train/test split, label encoding
- **pandas** — data handling
- **matplotlib** — charts

## 📁 Project Structure

```
house_price_prediction/
├── templates/                     # (template/static assets, if used)
├── app.py                         # Main Streamlit application
├── house_price_model.pkl          # Saved trained model
├── house_price_train_dataset.csv  # Training dataset
├── model_columns.pkl              # Saved feature columns used by the model
├── Procfile.txt                   # Deployment process file (e.g. for Heroku)
├── requirements.txt               # Python dependencies
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/house-price-prediction.git
   cd house-price-prediction
   ```

2. Create a virtual environment (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```

3. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

4. Run the app
   ```bash
   streamlit run app.py
   ```

5. Open the URL shown in the terminal (usually `http://localhost:8501`)

## 📊 Dataset

The app expects a CSV file named `house_price_train_dataset.csv` with the following columns:

| Column | Description |
|---|---|
| `City` | City name |
| `Locality` | Locality/area within the city |
| `Distance_from_CityCentre_km` (or `Distance_km`) | Distance from city centre in km |
| `Area_sqft` | House area in square feet |
| `BHK` | Number of bedrooms |
| `Land_Price_per_sqft` | Land price per square foot |
| `Total_Price_INR` | Target variable — total house price in INR |

## 🧠 How It Works

1. Categorical columns (`City`, `Locality`) are label-encoded.
2. Data is split into training (80%) and validation (20%) sets.
3. Three regression models are trained and scored using R².
4. The best-performing model is used for live predictions.
5. For a given city and budget, the app filters predicted prices within a ₹30L-below to ₹10L-above range of the budget and returns up to 15 sample listings.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙋‍♂️ Author

Built by Dhruv as a machine learning + Streamlit project.
