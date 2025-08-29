# Language Detection Model

This project is a simple language detection model using scikit-learn's Multinomial Naive Bayes classifier. It is implemented in a Jupyter Notebook and uses a dataset (`dataset.csv`) for training and prediction.

## How It Works
- The model is trained on the data provided in `dataset.csv`.
- It uses text features extracted via `CountVectorizer` or `TfidfVectorizer`.
- Predictions are made based on the patterns learned from the dataset.

## Important Note
**This model will only work correctly for languages and text styles present in the fitted `dataset.csv`.**
- If you change the dataset, retrain the model before making predictions.
- For best results, use input texts similar to those in the dataset.
- If you want to detect other languages or use different data, update `dataset.csv` and retrain the notebook cells.

## Usage
1. Clone this repository.
2. Place your `dataset.csv` in the project folder.
3. Open `model.ipynb` in Jupyter or VS Code.
4. Run all cells to train the model.
5. Use the prediction cell to test with your own text.

## Requirements
- Python 3.x
- pandas
- numpy
- scikit-learn

Install dependencies with:
```bash
pip install pandas numpy scikit-learn
```

## License
MIT
