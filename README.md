# PDF-Answering-AI

A system that lets users ask questions about the content of **PDF documents** (e.g. legal, compliance) and receive direct answers. It combines Large Language Models (LLMs) with Retrieval-Augmented Generation (RAG) to extract and generate contextually accurate responses.

---

## 🛠 Features

- Answer user queries directly from **complex PDF documents** using LLM + RAG  
- Document parsing & context retrieval pipeline using **LangChain**, **OpenAI APIs**, and **FAISS**  
- Semantic search for fast and accurate information extraction  
- Supports multiple domains: legal, insurance, compliance, etc.  
- Evaluation based on diverse test queries to ensure reliability  

---

## 📦 Installation

1. Clone the repo:  
   ```bash
   git clone https://github.com/Daddy-28/PDF-Answering-AI.git
   cd PDF-Answering-AI
2. Create a virtual environment and install dependencies:
    python3 -m venv venv
    source venv/bin/activate         # on Linux/Mac
    venv\Scripts\activate            # on Windows
    pipinstall -r requirements.txt

3. Set up your API keys (e.g. OpenAI) in environment variables (e.g. OPENAI_API_KEY).

 🚀 Usage

Place your PDF(s) in a folder (e.g. pdfs/).

Run the document ingestion pipeline to parse and index content.

Use the query interface (CLI, notebook, or web app) to ask questions.

The system retrieves relevant passages (via FAISS) and generates answers using the LLM.

Example (in a notebook or script):

from pdf_answering import PDFAnsweringSystem

system = PDFAnsweringSystem(/* config */)
answer = system.query("What are the compliance requirements for …?")
print(answer)

📐 Architecture Overview

Document Parsing: Text extraction from PDF, chunking, preprocessing

Indexing & Retrieval: Embeddings + FAISS for semantic search

Query Handling: Use LangChain to retrieve relevant context + call LLM

Answer Generation: RAG approach ensures answers are grounded in document content

Evaluation: Tested with queries across legal, insurance, compliance domains

📊 Evaluation

Performance is measured with varied test queries across multiple domains. The system is validated for correctness, consistency, and reliability in generating answers from documents.

🧩 Potential Extensions

Add support for more document formats (Word, HTML)

Implement a web UI or chatbot front-end

Incorporate document summarization

Fine-tune or experiment with different embedding models

