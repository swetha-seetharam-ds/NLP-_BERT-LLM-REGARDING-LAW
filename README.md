# NLP-_BERT-LLM-REGARDING-LAW
CREATING THE INTERACTIVE WEB APPLICATION FOR CITIZENS AND FOR LAWYERS
# ⚖️ Legal Semantic Search System

A hybrid AI-powered legal search engine that maps user complaints to relevant IPC sections using modern NLP techniques.

---

## 🚀 Features
- 🔍 Semantic search using Sentence Transformers  
- ⚡ Fast retrieval with FAISS  
- 🤖 Explanation layer (LLM-ready)  
- 🔗 Hybrid search concept (RRF-ready architecture)  
- 🌐 Scalable & deployable  

---

## 🧠 How It Works
1. User enters a complaint  
2. Text is converted into embeddings  
3. FAISS retrieves closest matches  
4. Results mapped to IPC sections  
5. Explanation generated  

---

## 🛠️ Tech Stack
- Python  
- Sentence Transformers  
- FAISS  
- Pandas / NumPy  

---

## 📦 Installation

```bash
pip install -r requirements.txt
```

---

## 📁 Project Structure

```
legal-semantic-search/
│
├── app.py
├── requirements.txt
├── README.md
├── .env.example
└── LICENSE
```

---

## ▶️ Usage

```python
from app import search

results = search("someone stole my phone")

for r in results:
    print(r)
```

---

## 💻 Core Code (Simplified)

```python
import os
import numpy as np
import pandas as pd
import faiss
from sentence_transformers import SentenceTransformer

API_KEY = os.getenv("API_KEY")

data = pd.DataFrame({
    "ipc_section": ["IPC 379", "IPC 420"],
    "description": ["theft of property", "cheating and fraud"]
})

model = SentenceTransformer('all-MiniLM-L6-v2')

corpus = data["description"].tolist()
embeddings = model.encode(corpus)

dimension = embeddings.shape[1]
index = faiss.IndexFlatL2(dimension)
index.add(np.array(embeddings))

def search(query, k=3):
    query_vec = model.encode([query])
    distances, indices = index.search(np.array(query_vec), k)

    results = []
    for idx in indices[0]:
        results.append({
            "ipc_section": data.iloc[idx]["ipc_section"],
            "description": data.iloc[idx]["description"]
        })

    return results

def explain(ipc_section, description):
    return f"{ipc_section}: This refers to {description}."
```

---

## 🔐 Environment Variables

Create a `.env` file:

```
API_KEY=YOUR_API_KEY_HERE
```

---

## ⚠️ Disclaimer
This project is for educational purposes only and does not provide legal advice.

---

