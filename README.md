# 🧠 AI Resume Analyzer  
**ML + NLP + LangChain + FastAPI + Streamlit**

---

## 📌 Project Overview

AI Resume Analyzer is an end-to-end beginner-friendly project that demonstrates how to build a complete AI system — not just a model.

The system:
1. Uses **Machine Learning** to predict a suitable job role from resume text  
2. Uses **LangChain + LLM** to generate career advice  
3. Uses an **Output Parser** to keep responses structured  
4. Exposes functionality via an **API**  
5. Displays results in a **Streamlit UI**  

This project focuses on **system thinking**, not model complexity.

---

## 🎯 What the Project Does

### Input  
- Resume text (pasted by the user)

### Output  
- Predicted job role  
- Missing skills  
- Improvement suggestions  
- Learning roadmap  

All results are returned in a clean, structured format.

---

## 🔁 System Flow

User (Streamlit)  
→ API (FastAPI / Flask)  
→ ML Model (Logistic Regression + TF-IDF)  
→ LangChain (LLM Prompt)  
→ Output Parser  
→ API Response (JSON)  
→ Streamlit UI  

---

## 🧩 Tech Stack

### Machine Learning
- Logistic Regression  
- TF-IDF Vectorizer  
- scikit-learn  

### NLP
- Text preprocessing using TF-IDF  

### LLM Layer
- LangChain  
- PromptTemplate  
- Output Parser  

### Backend
- FastAPI (or Flask)

### Frontend
- Streamlit  

---

## 📁 Project Structure

```
AI-Resume-Analyzer/
│
├── ML/
│   ├── data.py
│   └── resume_role_model.pkl
│
├── langchain_app/
│   ├── __init__.py
│   ├── llm_service.py
│   └── requirements.txt
│
├── API/
│   └── main.py
│
├── UI/
│   └── app.py
│
├── data/
│   ├── data.ipynb
│   └── resume_sample_dataset.csv
│
├── images/
│   └── ui.png
│
├── project_test.py
└── README.md
```

---

## 🧠 How It Works (Step-by-Step)

1. User enters resume text in Streamlit  
2. API receives the text  
3. ML model converts text to numbers using TF-IDF  
4. Logistic Regression predicts the job role  
5. LangChain generates career advice based on role + resume  
6. Output Parser enforces structured output  
7. API returns clean JSON  
8. UI displays results  

---

## 🤖 Why Logistic Regression?

- The task is **classification**, not regression  
- Simple, interpretable, and fast  
- Ideal for beginner ML pipelines  
- Keeps focus on architecture and flow  

---

## 🧪 Dataset

The dataset contains two columns:

| Column | Description |
|------|-------------|
| resume_text | Resume content |
| job_role | Target label |

---

## 🚀 How to Run

### 1. Open the project directory (WSL Ubuntu)
```bash
cd /home/ankit/ML-project/AI-Resume-Analyzer
```

### 2. Create and set up the virtual environment (`.venv`)
Create `.venv` and install only the packages required by the project:
```bash
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/pip install fastapi uvicorn streamlit requests pandas numpy scikit-learn joblib python-dotenv langchain-core langchain-huggingface huggingface-hub
```

*(If you already have `.venv` set up, you can activate it with `source .venv/bin/activate` or invoke `.venv/bin/python` directly.)*

### 3. Configure environment variables
Create a `.env` file in the project root with your Hugging Face API token (needed by `langchain_app/llm_service.py` for `/predict`):
```env
HUGGINGFACEHUB_API_TOKEN=your_huggingface_token_here
```

### 4. Train / update the ML model (optional if `ML/resume_role_model.pkl` already exists)
Run from the project root so paths resolve cleanly:
```bash
.venv/bin/python ML/data.py
```
This trains the TF-IDF + Logistic Regression pipeline on `data/resume_sample_dataset.csv` and saves `ML/resume_role_model.pkl`.

### 5. Start the FastAPI backend (Terminal 1)
Run from the project root so `API` and `langchain_app` are importable:
```bash
.venv/bin/uvicorn API.main:app --host 0.0.0.0 --port 8000 --reload
```
- API root: `http://127.0.0.1:8000/`
- Interactive Swagger docs: `http://127.0.0.1:8000/docs`

### 6. Start the Streamlit UI (Terminal 2)
In a second terminal, from the project root:
```bash
.venv/bin/streamlit run UI/app.py --server.port 8501 --server.address 0.0.0.0
```
- Streamlit app: `http://127.0.0.1:8501`

### 7. Stopping the servers
Press `Ctrl+C` in each terminal to stop FastAPI and Streamlit.

---

## 📌 Learning Outcomes

- Understand how text becomes numbers (TF-IDF)  
- Apply ML classification in a real system  
- Use LangChain for controlled LLM usage  
- Enforce structured AI output  
- Build API + UI integration  

---

## ⚠️ Limitations

- Small dataset  
- Simple ML model  
- No authentication or database  
- Intended for learning, not production  

---
## Project UI

![UI Screenshot](images/ui.png)