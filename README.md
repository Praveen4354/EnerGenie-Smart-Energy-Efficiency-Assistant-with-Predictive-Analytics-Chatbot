# ⚡ EnerGenie – Smart Energy Efficiency Assistant with Predictive Analytics & Chatbot

EnerGenie is an AI-powered assistant that predicts household or industrial energy usage, estimates electricity bills, and recommends smart energy-saving actions. It combines predictive machine learning models with an interactive Streamlit dashboard and a real-time chatbot assistant to deliver a comprehensive energy optimization tool.

> 🧠 **Note**: This is a **conceptual showcase**. The original source code was lost, but the methodology, results, and design are fully documented and reproducible.

---

## 📌 Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Models Used](#models-used)
- [Performance Metrics](#performance-metrics)
- [Interface Highlights](#interface-highlights)
- [Deployment Plan](#deployment-plan)
- [Authors](#authors)
- [License](#license)

---

## 🚀 Project Overview

EnerGenie addresses the need for smarter energy usage in homes and businesses. It leverages machine learning models to:
- Forecast power consumption
- Predict electricity bills
- Classify consumption patterns
- Offer AI-powered energy-saving recommendations
- Support user interaction via chatbot

It enables sustainable decision-making and reduces electricity costs.

---

## 🌟 Key Features

- 🔮 **Energy Forecasting** using LSTM, LightGBM, and XGBoost
- 💸 **Electricity Bill Estimation** with real-time input
- 🧠 **Smart Tips**: Personalized energy-saving recommendations using Random Forest classification
- 💬 **AI Chatbot** using Gemini API
- 🌐 **Streamlit Dashboard** for real-time predictions and interaction

---

## 🔧 Tech Stack

| Area              | Technologies Used                             |
|-------------------|-----------------------------------------------|
| ML Models         | LSTM (Keras), LightGBM, XGBoost, RandomForest |
| UI/Frontend       | Streamlit                                      |
| Visualization     | Matplotlib, Seaborn                            |
| Chatbot           | Gemini API (Conversational AI)                |
| Serialization     | Pickle                                         |
| Dataset           | Energy time-series dataset (smart meter)      |
| Language          | Python                                         |

---

## 🧱 Architecture

[ Dataset ] → [ Preprocessing ] → [ Model Training (LSTM, XGBoost, LGBM) ]
→ [ Model Evaluation ] → [ Deployment via Streamlit UI + Chatbot ]


---

## 📊 Models Used

| Model    | Purpose                          | R² Score | RMSE   | MAE    |
|----------|----------------------------------|----------|--------|--------|
| LSTM     | Time-series forecasting          | 0.9972   | 0.0551 | 0.0393 |
| LightGBM | Electricity bill estimation      | 0.9991   | 0.0311 | 0.0185 |
| XGBoost  | Power consumption forecasting    | 0.9991   | 0.0308 | 0.0180 |
| RF       | Consumption-level classification | 95.94%   | –      | –      |

---

## 🖼️ Interface Highlights

- **Dashboard Home** – Overview of energy analytics
- **Power Predictor** – Input fields + prediction chart
- **Bill Estimator** – Monthly cost calculator
- **Energy Tips** – Low/Medium/High usage advice
- **Chatbot Assistant** – Real-time Q&A via Gemini

---

## 🚀 Deployment Plan

Models were serialized using `Pickle` and loaded in a `Streamlit` web app. Users interact with the system in a browser to:
- View live predictions
- Access bill estimations
- Talk to the chatbot
- Receive recommendations

---

## 📝 License

This project is a research/academic prototype. Reuse is permitted with citation.

---
## 📎 Reference

See the full concept paper here: [`Energenie.pdf`](./Energenie.pdf)





[ Dataset ] → [ Preprocessing ] → [ Model Training (LSTM, XGBoost, LGBM) ]
→ [ Model Evaluation ] → [ Deployment via Streamlit UI + Chatbot ]
