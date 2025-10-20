# Blood Pressure Prediction Using 1D-ResNet

This project focuses on predicting **Systolic Blood Pressure (SBP)** and **Diastolic Blood Pressure (DBP)** from **PPG (Photoplethysmogram) signals** using a **1D-ResNet deep learning architecture**. The model is trained on preprocessed waveform data and outputs continuous blood pressure values.

---

## 📌 Project Structure


---

## 📌 Features

- Predicts **SBP** and **DBP** from PPG signals  
- Uses **1D-ResNet architecture** for feature extraction  
- Trained on **MIMIC waveform dataset**  
- Works on raw PPG after preprocessing (bandpass filtering and scaling)  
- Easy to reproduce and run through notebook

---

## 📌 Model Download

Because the `.keras` file is larger than **100MB**, GitHub does not allow uploading it directly.  
You can download the trained model from the link below:

👉 **Download Model:** `https://drive.google.com/uc?export=download&id=1aLenifFxpG-rThC8gSV-KG4ZvCeECHvc`

After downloading, place the file inside:
BloodPressure-Prediction/model/resnet50_1d_best_model.keras

---

## 📌 How to Run

### 1️⃣ Install Requirements

```bash
pip install -r requirements.txt
jupyter notebook notebook/Final_ResNet.ipynb
from tensorflow.keras.models import load_model
import numpy as np

model = load_model("model/resnet50_1d_best_model.keras")
ppg_input = np.load("sample_ppg.npy")   # example preprocessed signal
prediction = model.predict(ppg_input)
print("Predicted SBP, DBP:", prediction)

