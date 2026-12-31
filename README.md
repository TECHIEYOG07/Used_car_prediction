[README (1).md](https://github.com/user-attachments/files/37048406/README.1.md)
# Used Car Price Prediction

A machine learning project that estimates the price of a used car from its details.

## How it works

1. **Cleaning:** fills missing values and converts mileage and price text into numbers.
2. **Feature preparation:** groups rare categories, one-hot encodes them, frequency-encodes the car model and scales numeric columns.
3. **Target:** log-transforms the price to reduce the effect of very expensive cars.
4. **Model:** trains a Gradient Boosting Regressor on an 80/20 train-test split.
5. **Prediction:** asks for a car's details and prints an estimated price. The trained model is saved with Joblib.

## Results (test set, log price)

| Metric | Score |
| --- | --- |
| R² | 0.74 |
| Mean Absolute Error | 0.30 |
| Root Mean Squared Error | 0.45 |

## Dataset

The notebook reads `used_cars.csv`, which is not included in this repository. It uses these columns: `brand`, `model`, `model_year`, `milage`, `fuel_type`, `engine`, `transmission`, `ext_col`, `int_col`, `accident`, `clean_title` and `price`.

## Tools

Python, Pandas, NumPy, Scikit-learn, Joblib, Google Colab

## Run it

1. Open `Used_Car_Prediction.ipynb` in Google Colab or Jupyter.
2. Upload `used_cars.csv` and update the file path if needed.
3. Run the cells and enter the car details when asked. Type values with the same spelling and capitals as in the dataset.

## Limitations

- Predictions for rare brands or models are likely to be less accurate.
- The estimate is for learning purposes and is not a market valuation.

