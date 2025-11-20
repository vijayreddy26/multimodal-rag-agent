### Multimodal RAG with CLIP and GPT-4 Turbo
This project demonstrates a Multimodal Retrieval-Augmented Generation (RAG) pipeline using CLIP (Contrastive Language-Image Pre-training) for unified text and image embeddings, FAISS for fast similarity search, and OpenAI's GPT-4 Turbo for the final question-answering.

The system processes PDF documents, extracts both text chunks and images, embeds them into a single vector space, and retrieves the most relevant multimodal context to answer user queries.

### Key Technologies
Embeddings & Retrieval: transformers (CLIP), FAISS

LLM: langchain-openai (GPT-4 Turbo or GPT-4o)

Document Processing: fitz (PyMuPDF)

Core Framework: langchain-core, langchain-community

### Setup and Installation
Create and Activate Environment:

## Bash

conda create -n multimodal-rag python=3.10
conda activate multimodal-rag
Install Required Libraries:

## Bash

pip install langchain-core langchain-openai langchain-community langchain-text-splitters \
    transformers torch numpy scikit-learn pillow PyMuPDF faiss-cpu python-dotenv
