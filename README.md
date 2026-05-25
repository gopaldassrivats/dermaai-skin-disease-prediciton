# DermaAI – Skin Disease Prediction System

A machine learning-based system that predicts skin diseases using image inputs and clinical metadata.

## 🔥 Key Features
- Multi-label skin disease prediction
- Image + metadata fusion
- Automated preprocessing and classification pipeline
- Handles missing image data
- Real-time prediction support

## 🧠 Tech Stack
- Python
- TensorFlow / Keras
- Scikit-learn
- LightGBM
- NumPy, Pandas

## 📊 Dataset
- SCIN Dataset (Google Health)
- Includes clinical metadata + dermatology images

## ⚙️ How it Works
1. Preprocess images and metadata
2. Extract features using CNN
3. Combine features using fusion model
4. Predict disease probabilities

## 📁 Project Structure
- `dermaai_model.ipynb` – Main model implementation

## 🚀 How to Run
```bash
pip install -r requirements.txt
jupyter notebook