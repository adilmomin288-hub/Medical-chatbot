# 🏥 Medical Chatbot using RAG, LangChain & OpenAI

## 📌 Project Overview

Medical Chatbot is an AI-powered healthcare assistant that uses Retrieval-Augmented Generation (RAG) to answer medical-related queries based on a medical dataset. The chatbot retrieves relevant information from a vector database and generates accurate responses using OpenAI's language model.

---

## 🚀 Features

* Medical Question Answering
* Retrieval-Augmented Generation (RAG)
* Semantic Search using FAISS
* OpenAI LLM Integration
* Streamlit Web Interface
* Medical Dataset Processing
* Fast and Accurate Responses

---

## 🛠️ Technologies Used

* Python
* Streamlit
* LangChain
* OpenAI
* FAISS
* Pandas
* NumPy
* Scikit-Learn
* Python Dotenv

---

## 📂 Project Structure

medical-chatbot/

├── Data/

│   └── medical_records_dataset.csv

├── vector_store/

├── app.py

├── ingest.py

├── requirements.txt

├── .env

├── .gitignore

└── README.md

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/adilmomin288-hub/medical-chatbot.git
cd medical-chatbot
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Configure OpenAI API Key

Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_api_key
```

---

## 📊 Create Vector Database

```bash
python ingest.py
```

This command:

* Loads medical dataset
* Creates embeddings
* Generates FAISS vector store
* Saves vector database locally

---

## ▶️ Run Application

```bash
streamlit run app.py
```

or

```bash
python -m streamlit run app.py
```

---

## 💬 Example Questions

* What are the symptoms of diabetes?
* What causes hypertension?
* Explain heart disease.
* How can diabetes be prevented?
* What are common medical risk factors?

---

## 🧠 RAG Workflow

Medical Dataset

↓

Document Processing

↓

Text Chunking

↓

OpenAI Embeddings

↓

FAISS Vector Database

↓

Similarity Search

↓

OpenAI GPT Model

↓

Medical Response

---

## 📈 Future Enhancements

* PDF Medical Reports Analysis
* Voice-Based Medical Assistant
* Multi-Language Support
* Medical Image Analysis
* Appointment Recommendation System

---

## 👨‍💻 Author

**Adil Momin**

GitHub: https://github.com/adilmomin288-hub

---

## ⚠️ Disclaimer

This chatbot is for educational and research purposes only. It does not replace professional medical advice, diagnosis, or treatment.
