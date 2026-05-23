# RAG Document Chatbot

## Overview
This project implements a Retrieval-Augmented Generation (RAG) system for document-based question answering. The system retrieves relevant text passages from a knowledge source and uses them to generate more accurate and grounded answers.

## Project Goal
The goal of this project is to improve factual question answering by combining information retrieval techniques with language model reasoning. Instead of relying only on a language model's memory, the system first finds relevant context and then uses that context to answer user questions.

## Features
- Document preprocessing and text chunking
- Dense retrieval using sentence embeddings
- FAISS vector search
- BM25 keyword-based retrieval
- Hybrid retrieval approach
- Reranking for better passage selection
- Evaluation using retrieval metrics
- Self-reflection concept for improving answer reliability

## Tools & Technologies
- Python
- Jupyter Notebook
- FAISS
- Sentence Transformers
- BM25
- NumPy
- Pandas
- Scikit-learn

## Project Workflow
1. Load and preprocess the dataset
2. Convert text into searchable chunks
3. Generate embeddings for document passages
4. Build a FAISS vector index
5. Retrieve relevant passages for a user query
6. Improve retrieval using BM25 and hybrid search
7. Rerank retrieved results
8. Evaluate retrieval performance

## Why RAG?
RAG helps reduce hallucinations by grounding answers in retrieved documents. This makes the system more reliable for question answering tasks where factual accuracy is important.

## How to Run
1. Clone the repository:

```bash
git clone https://github.com/gamalmohamed322/rag-document-chatbot.git
Install the required libraries:
pip install -r requirements.txt
Open the notebook:
jupyter notebook rag_document_chatbot.ipynb
My Contribution
Implemented document retrieval methods
Built dense retrieval using embeddings and FAISS
Compared retrieval approaches such as BM25, dense retrieval, and hybrid retrieval
Evaluated model performance using retrieval metrics
Documented the RAG workflow and results
Future Improvements
Add a simple web interface using Streamlit or Flask
Add support for uploading PDF documents
Improve answer generation with source citations
Evaluate generated answers, not only retrieved passages
Deploy the chatbot online


```text
requirements.txt

numpy
pandas
scikit-learn
faiss-cpu
sentence-transformers
rank-bm25
transformers
torch
jupyte

Description:

Retrieval-Augmented Generation chatbot for document-based question answering using FAISS, BM25, hybrid retrieval, and reranking.

Topics:

rag
nlp
python
faiss
sentence-transformers
bm25
information-retrieval
question-answering
chatbot
jupyter-notebook


