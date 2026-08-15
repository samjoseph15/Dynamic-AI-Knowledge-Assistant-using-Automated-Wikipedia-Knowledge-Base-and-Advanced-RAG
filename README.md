# 🤖 Dynamic-AI-Knowledge-Assistant-using-Automated-Wikipedia-Knowledge-Base-and-Advanced-RA

A **Retrieval-Augmented Generation (RAG)** application that allows users to ask questions and get answers from a custom AI knowledge base.

## 📌 Overview

The project uses document embeddings and a **FAISS vector database** to retrieve relevant information. An **Ollama LLM** then generates an answer based on the retrieved content.

## 🛠️ Technologies

* Python
* LangChain
* Hugging Face Embeddings
* FAISS
* Ollama – `llama3.2:1b`
* Streamlit

## 📂 Project Structure

```text
├── app.py
├── model.ipynb
├── rag_model.pkl
├── faiss-db/
└── cleaned_Ai_Knowledge_Base/
```

## ✨ Features

* Document-based question answering
* Semantic search using FAISS
* Hugging Face sentence embeddings
* Local LLM using Ollama
* Interactive Streamlit interface
* Source information for retrieved documents

## 🚀 How to Run

Install the required packages:

```bash
pip install streamlit langchain langchain-community langchain-huggingface faiss-cpu
```

Make sure Ollama is installed and `llama3.2:1b` is available.

Then run:

```bash
streamlit run app.py
```

The application can then be accessed through the Streamlit web interface.

## 📦 Model Files

* `rag_model.pkl` — stores the RAG model configuration.
* `faiss-db/` — contains the FAISS vector database used for semantic retrieval.

## 🎯 Purpose

This project demonstrates how **RAG, vector databases, embeddings, and local LLMs** can be combined to build a simple AI-powered knowledge assistant.
