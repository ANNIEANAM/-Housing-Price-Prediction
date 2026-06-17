# Multimodal House Price Prediction Using Images and Tabular Data

## Project Overview

This project implements a **multimodal machine learning model** to predict house prices by combining:

* House images (visual information)
* Structured tabular data (numerical features)

A Convolutional Neural Network (CNN) is used to extract features from images, while a dense neural network processes tabular data. Both feature representations are fused to predict house prices using regression.

---

## Objective

The objective of this project is to improve house price prediction accuracy by integrating:

* Visual features from house images
* Structured property attributes such as area, bedrooms, bathrooms, and zipcode

This allows the model to learn richer representations compared to using a single data source.

---

## Dataset

The dataset used is the **Houses Dataset**, which contains:

### Tabular Data

* Bedrooms
* Bathrooms
* Area
* Zipcode
* Price (target variable)

### Image Data

Each house includes four images:

* Bedroom view
* Bathroom view
* Kitchen view
* Frontal house view

Each house is linked using a unique house ID.

---

## Methodology

### 1. Data Preprocessing

* Loaded tabular data using Pandas
* Normalized numerical features using MinMaxScaler
* Loaded and resized images to 128 × 128 resolution using OpenCV
* Combined four images per house into a single tensor (128 × 128 × 12)
* Aligned image data with corresponding tabular records

---

### 2. Image Feature Extraction (CNN)

A Convolutional Neural Network (CNN) was used to extract meaningful visual features from house images.

Architecture includes:

* Convolutional layers for spatial feature extraction
* MaxPooling layers for downsampling
* Flatten layer for vector conversion
* Dense layer for image feature embedding

---

### 3. Tabular Feature Processing

A fully connected neural network processes structured data:

* Dense layers with ReLU activation
* Learns relationships between numerical features and house price

---

### 4. Feature Fusion

* CNN image features and tabular features are concatenated
* Combined representation is passed to regression layers

This enables the model to learn from both visual and structured information simultaneously.

---

### 5. Regression Model

The final output layer uses linear activation to predict house price as a continuous value.

---

## Model Architecture

* CNN branch for image feature extraction
* Dense neural network for tabular data processing
* Concatenation layer for feature fusion
* Fully connected regression head for final prediction

---

## Evaluation Metrics

### Mean Absolute Error (MAE)

Measures the average absolute difference between predicted and actual values.

### Root Mean Squared Error (RMSE)

Measures prediction error while penalizing large deviations more heavily.

---

## Results

After training the model, the following results were obtained:

* **Mean Absolute Error (MAE):** 283,713.09
* **Root Mean Squared Error (RMSE):** 379,690.18

---

## Results Interpretation

### Mean Absolute Error (MAE)

The model’s predictions deviate from actual house prices by approximately **283,713 on average**, indicating moderate prediction accuracy.

### Root Mean Squared Error (RMSE)

The higher RMSE value (379,690) suggests that the model makes some large prediction errors, especially on high-value or outlier houses.

### Key Insight

* The model successfully learns from both image and tabular data.
* However, prediction errors indicate room for improvement in feature learning and model tuning.
* RMSE being higher than MAE indicates presence of outliers in predictions.

---

## Technologies Used

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Pandas
* Scikit-learn


## Conclusion

This project demonstrates a **multimodal deep learning approach** for house price prediction. By combining CNN-based image features with structured tabular data, the model achieves improved representation learning and reasonable predictive performance.

