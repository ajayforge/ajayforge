# Hi, I'm Ajith S 👋

### AI/ML Engineer | Generative AI | Machine Learning

I'm an Electronics & Communication Engineering graduate building practical AI and machine learning projects with Python. I enjoy working with real-world datasets, evaluating models honestly (leakage checks, proper test sets) and turning notebooks into working applications.

---

## 🚀 What I Work With

- **Languages:** Python, SQL
- **Machine Learning:** Scikit-learn, Regression, Classification, Time Series, Model Evaluation, Hyperparameter Tuning
- **Deep Learning:** TensorFlow/Keras, PyTorch, CNNs, Transfer Learning (MobileNetV2)
- **Generative AI:** RAG, LangChain, ChromaDB, Hugging Face Sentence Transformers, Groq LLM, RAGAS, Streamlit
- **Backend & Deployment:** FastAPI, Streamlit Community Cloud, GitHub Codespaces
- **Data Analysis:** Pandas, NumPy, Statistics, EDA, Matplotlib, Seaborn, Power BI, Tableau
- **Databases:** MySQL, MongoDB
- **Tools:** Git, GitHub, Jupyter Notebook, Google Colab

---

## 📌 Featured Projects

### 🧠 Production RAG Assistant
Document Q&A with cited answers, built end-to-end as an API plus a web app.
[Live demo](https://rag-assistant-q3dx7kpzgrp99uph5tjvwk.streamlit.app) | [Code](https://github.com/ajayforge/rag-assistant)

- Hybrid retrieval (vector + BM25 with RRF), Groq LLM, page-level source citations
- Says "I don't know" when the answer is not in the documents
- Evaluated 4 retrieval methods on 18 questions: hybrid reached Hit@4 of 1.00
- FastAPI backend (`/ask`, `/upload`, `/health`) + Streamlit UI, deployed on Streamlit Cloud

**Stack:** Python, FastAPI, ChromaDB, Streamlit, Groq

[🔴 Live Demo](https://rag-assistant-q3dx7kpzgrp99uph5tjvwk.streamlit.app) · [View Code](https://github.com/ajayforge/rag-assistant)

### 🤖 RAG Chatbot over Research Papers
Document-grounded Q&A chatbot with source and page citations.
- Hybrid retrieval (vector + BM25 with reciprocal rank fusion), ChromaDB, Groq LLM
- RAGAS evaluation: faithfulness 0.883, answer relevancy 0.813; retrieval hit rate 0.90
- Correctly refused all 4 out-of-scope questions; Streamlit app included

[View Project](https://github.com/ajayforge/rag-chatbot-datamites-project5)

### 🫁 Pneumonia Chest X-ray Classification
Deep learning classifier for Normal vs Pneumonia X-rays.
- Baseline CNN vs MobileNetV2 transfer learning, class weights for imbalance
- Unseen test set: Recall 0.98, ROC-AUC 0.956
- Honest limitations documented (screening aid only, false alarms on Normal images)

[View Project](https://github.com/ajayforge/pneumonia-xray-classification)

### 🤟 Indian Sign Language Recognition
24-class sign image classifier using MobileNetV2 (PyTorch).
- Found that near-duplicate video frames would leak into a random split, so used a leakage-aware split
- Test accuracy 97.8%, macro F1 0.965; weak class analysed (V vs U/L/W)

[View Project](https://github.com/ajayforge/indian-sign-language-recognition)

### 🌧️ Rainfall Time Series Forecasting
12-month forecast of monthly rainfall and highest daily rainfall (Singapore, 1982-2020).
- Seasonal naive, monthly average, Holt-Winters and SARIMA with 8-year rolling-origin validation
- Showed that a simple seasonal average beats SARIMA for monthly totals

[View Project](https://github.com/ajayforge/rainfall-forecasting)

### 📡 Telecom Customer Churn Prediction
Classification project for customer churn.
- Compared 4 models, applied threshold tuning, generated churn probability and risk scores

[View Project](https://github.com/ajayforge/churn-prediction-telecom)

### 🏠 House Price Prediction
End-to-end regression on the Ames Housing dataset.
- 1,460 records, 81 features, 5 models compared, GridSearchCV tuning
- Test R²: 0.938, RMSE: 18,488.50

[View Project](https://github.com/ajayforge/house-price-prediction)

*More: [Heart Disease Prediction](https://github.com/ajayforge/heart-disease-prediction) · [Bike Rental Prediction](https://github.com/ajayforge/bike-rental-prediction) · [Rice Leaf Disease Detection](https://github.com/ajayforge/riceleaf-disease-detection)*

---

## 🎯 Currently Exploring
- AI agents (next project)
- Production-oriented GenAI and RAG systems
- Deep Learning for computer vision
- Agentic AI

---

## 🤝 Connect With Me
- **LinkedIn:** [Ajith S](https://www.linkedin.com/in/ajayforge)
- **GitHub:** [@ajayforge](https://github.com/ajayforge)

⭐ Thanks for visiting my profile!
