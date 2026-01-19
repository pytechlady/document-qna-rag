# document-qna-rag
A Document Question &amp; Answering system built with Hugging Face Transformers using Retrieval-Augmented Generation (RAG).

# Document Q&A with Hugging Face (RAG)

A Document Question & Answering (Q&A) system that allows users to upload documents and ask questions about their content.  
The application uses **Retrieval-Augmented Generation (RAG)** with Hugging Face models to provide accurate, context-aware answers.

---

## Features

- Upload and process text or PDF documents
- Semantic search using embeddings
- Context-aware answers using large language models
- Simple and extensible architecture
- Ready for deployment (local or Hugging Face Spaces)

---

## Architecture Overview

    Documents → Chunking → Embeddings → Vector Store (FAISS)
    ↓
    User Question → Embedding → Similarity Search → LLM → Answer

---

## Tech Stack

- **Python 3.10+**
- **Hugging Face Transformers**
- **Sentence Transformers**
- **FAISS** (vector similarity search)
- **Gradio / Streamlit** (UI – planned)

---

## Models Used

### Embeddings
- `sentence-transformers/all-MiniLM-L6-v2`

### Language Model
- `google/flan-t5-base` (initial version)
- *(Optional upgrade: Mistral / Zephyr)*

---

## Project Structure (Planned)
    document-qna-rag/
    │
    ├── data/ # Sample documents
    ├── app/ # Application logic
    │ ├── loader.py # Document loading & chunking
    │ ├── embeddings.py # Embedding generation
    │ ├── retriever.py # FAISS similarity search
    │ └── qa.py # Question answering logic
    │
    ├── ui/ # Web interface
    │ └── app.py
    │
    ├── requirements.txt
    ├── README.md
    └── .gitignore

---

## Setup Instructions (Coming Soon)

```bash
git clone https://github.com/pytechlady/document-qna-rag.git
cd document-qna-rag
pip install -r requirements.txt
```

---

## Example Use Case

- Upload a PDF or text document
- Ask: ```What is the main topic of this document?```
- Receive an answer grounded in the document content

---

## Roadmap

 * Document ingestion (PDF + TXT)
 * Chunking & embeddings
 * FAISS-based retrieval
 * Q&A pipeline
 * Web UI
 * Hugging Face Spaces deployment
 * Multi-document support

---

## Learning Goals
- This project is designed to help learn:
 * Hugging Face ecosystem
 * Semantic search & embeddings
 * RAG architecture
 * Model inference & optimisation
 * Building real-world NLP applications

---

## License
- MIT License

---

## Acknowledgements
- Hugging Face
- Sentence Transformers
- FAISS by Facebook AI
 
