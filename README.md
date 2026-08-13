# House Price Prediction

A machine learning web application that predicts house prices based on property features such as overall quality, living area, garage area, number of bathrooms, lot area, and other relevant attributes.

## Features

* House price prediction using a trained XGBoost model
* Interactive Streamlit interface
* User-friendly input forms
* Handles numerical and categorical features
* Real-time prediction
* Model saved and loaded using Joblib

## Tech Stack

* Python
* Pandas
* XGBoost
* Joblib
* Streamlit
* Scikit-learn

## Project Structure

```text
House Price Prediction/
│── app.ipynb
├── app.py
├── xgb_model.joblib
├── requirements.txt
└── README.md
```

## Installation

Clone the repository and install the required dependencies:

```bash
git clone <your-repository-url>
cd "House Price Prediction"
pip install -r requirements.txt
```

## Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## Model Inputs

The application uses the following features:

* Overall Quality
* Ground Living Area
* Garage Area
* First Floor Surface Area
* Full Bathrooms
* Year Built
* Year Remodeled
* Masonry Veneer Area
* Fireplaces
* Basement Finished Area
* Lot Frontage
* Wood Deck Area
* Open Porch Area
* Lot Area
* Central Air

## How It Works

1. The user enters the property details through the Streamlit interface.
2. The input data is converted into a Pandas DataFrame.
3. Categorical values such as `CentralAir` are converted into numerical values.
4. The trained XGBoost model processes the input.
5. The application displays the predicted house price.

## Future Improvements

* Improve model accuracy through feature engineering and hyperparameter tuning
* Add data visualization and prediction insights
* Add multiple machine learning models for comparison
* Deploy the application publicly
* Improve UI/UX and mobile responsiveness

## License

This project is created for learning and portfolio purposes.
