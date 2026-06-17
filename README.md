# 🌾 Desert AgriTech
### World's First AI-Powered Desert Hydroponic Intelligence System

[![Python](https://img.shields.io/badge/Python-3.x-blue)](https://python.org)
[![XGBoost](https://img.shields.io/badge/XGBoost-92.50%25-green)](https://xgboost.readthedocs.io)
[![Flask](https://img.shields.io/badge/Flask-API-red)](https://flask.palletsprojects.com)
[![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-orange)](https://streamlit.io)

---

## 🎯 Problem Statement
Saudi Arabia imports **80%+ of its food** due to extreme desert conditions.
This AI system tells farmers exactly **what to grow, when to water, and how to optimize** — even in **55°C desert heat.**

---

## 🚀 Features
- 🌾 **AI Yield Prediction** — XGBoost model (92.50% accuracy)
- 🌱 **Crop Recommendation** — 50 desert-suitable crops ranked by soil match
- 📅 **Growth Schedule** — Day-wise crop timeline with harvest alerts
- 🛡️ **Desert Shield** — Heat, rain & wind protection system
- 📖 **AI Cultivation Engine** — Complete growing playbook
- 🔧 **IoT Hardware Integration** — ESP32 + DHT22 + soil/pH sensors
- 📱 **Multi-Platform** — Works on mobile, laptop & LCD display

---

## 📊 Model Performance
| Metric | Value |
|--------|-------|
| R² Score | 92.50% |
| RMSE | 0.54 kg |
| Training Samples | 5,000 |
| Features | 13 |
| Crops Supported | 50 |

---

## 🔧 Tech Stack
| Category | Tools |
|----------|-------|
| ML/AI | XGBoost, Scikit-learn, Pandas, NumPy |
| Backend | Flask, Python |
| Frontend | HTML, CSS, JavaScript |
| Dashboard | Streamlit |
| IoT | ESP32, DHT22, Soil Moisture, pH, LDR |
| Simulation | Wokwi ESP32 Simulator |

---

## 📁 Project Structure
desert-agritech/
├── api/
│   ├── app1.py          ← Flask Server
│   └── templates/       ← HTML Pages (10 pages)
├── dashboard/
│   └── app.py           ← Streamlit Dashboard
├── notebooks/
│   ├── 00_dataset_generation.ipynb
│   ├── 01_EDA.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_ml_model.ipynb
│   └── 04_crop_recommendation.ipynb
├── data/
│   ├── raw/             ← Original dataset
│   └── processed/       ← Cleaned dataset
└── models/
├── xgboost_yield_model.pkl
└── crops_combined.pkl



---

## 🌐 Web Dashboard Pages
| Page | URL | Description |
|------|-----|-------------|
| Home | / | Yield Predictor |
| Smart Predict | /predict-options | 3 prediction modes |
| Crop Recommend | /crop | AI crop ranking |
| Schedule | /schedule | Growth timeline |
| Model Insights | /insights | Performance metrics |
| Hardware Guide | /hardware | IoT setup guide |
| Desert Shield | /protection | Crop protection |
| AI Playbook | /playbook | 50 crop guides |
| Join the Oasis | /contact | Contact & vision |
| About | /about | Project details |

---

## ⚡ Quick Start

### Flask Dashboard
```bash
cd desert-agritech
agrienv\Scripts\activate
python api/app1.py
# Open: http://127.0.0.1:5000


streamlit run dashboard/app.py
# Open: http://localhost:8501



🔌 IoT Hardware
|Component    |Purpose                    
|-------------|---------------------------|
|ESP32        |Main microcontroller + WiFi
|DHT22        |Temperature + Humidity    
|Soil Moisture|Soil water content         
|pH Sensor    |Water acidity             
|LDR Module   |Light intensity


🗺️ Target Regions

	•	🇸🇦 Saudi Arabia — Vision 2030 food security
	•	🇦🇪 UAE — Dubai vertical farms
	•	🇮🇳 India — Rajasthan/Gujarat arid zones

👨‍💻 Developer

Mohammad Saad Nanawala
Computer Engineering — GEC Gandhinagar (GTU)

