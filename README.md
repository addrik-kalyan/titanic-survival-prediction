# 🚢 Titanic Survival Predictor

A machine learning project that predicts whether a passenger survived the Titanic disaster using passenger data and a neural network model built with TensorFlow/Keras.

This project explores data preprocessing, feature selection, deep learning model creation, and prediction using the famous Titanic dataset. Think of it as teaching a small digital oracle to read passenger records instead of tea leaves. 🌊

---

# 📌 Project Overview

The notebook performs the following steps:

* Loads the Titanic dataset using Pandas
* Selects important passenger features
* Handles missing values
* Converts data into NumPy arrays
* Builds a neural network using TensorFlow/Keras
* Trains the model on survival data
* Predicts survival probabilities

---

# 🧠 Features Used

The model uses the following input features:

| Feature  | Description                       |
| -------- | --------------------------------- |
| `Pclass` | Passenger class                   |
| `Age`    | Passenger age                     |
| `SibSp`  | Number of siblings/spouses aboard |
| `Parch`  | Number of parents/children aboard |
| `Fare`   | Ticket fare                       |

Target variable:

* `Survived`

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* TensorFlow / Keras
* Matplotlib
* Jupyter Notebook

---

# 📂 Project Structure

```bash
Titanic-Survival-Predictor/
│
├── Titanic Survival Predictor.ipynb
├── Titanic-Dataset.csv
└── README.md
```

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Titanic-Survival-Predictor.git
cd Titanic-Survival-Predictor
```

Install dependencies:

```bash
pip install pandas numpy matplotlib tensorflow jupyter
```

---

# ▶️ Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```bash
Titanic Survival Predictor.ipynb
```

Run all cells to train the model and generate predictions.

---

# 🧱 Neural Network Architecture

The project uses a simple feedforward neural network:

```python
model = Sequential()

model.add(Dense(16, activation='relu', input_shape=(5,)))
model.add(Dense(8, activation='relu'))
model.add(Dense(1, activation='sigmoid'))
```

### Output Layer

* `sigmoid` activation is used for binary classification.
* Output values range between 0 and 1 representing survival probability.

---

# 📈 Model Training

```python
model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['accuracy']
)

model.fit(X, Y, epochs=20)
```

The model is trained using:

* Adam Optimizer
* Binary Crossentropy Loss
* Accuracy Metric

---

# 🔮 Sample Prediction

```python
prediction = model.predict(X[:5])
print(prediction)
```

The output represents the probability of survival for each passenger.

---

# 🚀 Future Improvements

Possible upgrades for the project:

* Add train/test split evaluation
* Improve feature engineering
* Normalize numerical features
* Add visualization dashboards
* Compare multiple ML models
* Deploy as a web app using Flask or Streamlit

---

# 📊 Dataset

Dataset used:

* Titanic Dataset (Kaggle)

Common columns include passenger information such as age, fare, class, and survival status.

---

A century-old shipwreck turned into one of machine learning’s most famous starter datasets. This project is a compact launchpad into neural networks, preprocessing, and predictive modeling. Tiny model, big iceberg energy. 🧊
