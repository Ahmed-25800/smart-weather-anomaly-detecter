🌦️ Smart Weather Anomaly Detector using LSTM Encoder-Decoder Autoencoder

Project Overview

- Developed an anomaly detection system for weather time-series data using an LSTM Encoder-Decoder Autoencoder.
- The model learns normal weather patterns and identifies unusual sequences based on reconstruction error.
- Built and trained using PyTorch in Google Colab.

---

Objective

- Detect anomalous weather patterns from historical weather data.
- Learn normal weather behavior using an LSTM Autoencoder.
- Identify anomalies using reconstruction error instead of direct classification.

---

Dataset

The dataset contains the following features:

- Reading ID
- Temperature (°C)
- Humidity (%)
- Wind Speed (km/h)
- Label (Normal / Anomaly)

Features used for training:

- Temperature
- Humidity
- Wind Speed

Label usage:

- Used only for model evaluation.
- Not used during model training.

---

Data Preprocessing

- Loaded the dataset using Pandas.
- Checked for missing values.
- Checked for duplicate records.
- Selected the required weather features.
- Standardized the data using StandardScaler.
- Generated 14-day sequences using a sliding window approach.

---

Model

- LSTM Encoder
- LSTM Decoder
- LSTM Encoder-Decoder Autoencoder
- Mean Squared Error (MSE) Loss
- Adam Optimizer

---

Training

- Trained the autoencoder using only normal weather sequences.
- Batch size: 32
- Epochs: 50
- Learning rate: 0.001

---

Anomaly Detection

- Reconstructed each test sequence using the trained autoencoder.
- Calculated the reconstruction error for every sequence.
- Used a reconstruction error threshold to classify sequences as Normal or Anomaly.

---

Model Performance

- Accuracy: 92.5%
- Precision: 100%
- Recall: 26%
- F1-Score: 42%

---

Libraries Used

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

Files

- Weather_Anomaly_Detection.ipynb – Complete project implementation.
- synthetic_weather_data.csv – Weather dataset.
- README.md – Project documentation.

---

Author

Huzaifa Ahmed
