# EchoMed – Parkinson’s Detection App  

EchoMed is a biomedical web application built using **Flask** and **Machine Learning** to assist in the detection of Parkinson’s disease through analysis of patient voice recordings.  

---

## 🚀 Features  
- Upload or record patient voice samples  
- Extract **MFCC (Mel-Frequency Cepstral Coefficients)** features from audio  
- Preprocess and scale audio data for analysis  
- Predict whether the patient is **Healthy** or has **Parkinson’s disease** using a trained ML model  
- Simple and user-friendly web interface  

---

## 🛠️ Tech Stack  
- **Backend:** Python, Flask  
- **ML/Audio Processing:** scikit-learn, pydub, joblib, MFCC feature extraction  
- **Frontend:** HTML, CSS (Flask templates)  
- **Other Tools:** Pickle/Joblib for model persistence  

---

## 📂 Project Structure  
echomed/
│── app.py # Flask application entry point
│── feature.py # Audio feature extraction (MFCC)
│── train.py # Training script for ML model
│── parkinson_audio_model.pkl # Pre-trained model
│── scaler.pkl # Preprocessing scaler
│── templates/ # HTML templates for UI
│── data/ # Audio dataset (healthy / parkinson samples)



execution 
python feature.py # generates scaler.pkl
python train.py # generates parkinson_audio_model.pkl
python app.py #Open your browser and navigate to http://127.0.0.1:5000/

---

### 📄 **requirements.txt**

```txt
Flask
joblib
pydub
scikit-learn
numpy

