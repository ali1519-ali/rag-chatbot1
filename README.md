# RAG Book Chatbot

## Overview
This repository contains a Retrieval-Augmented Generation (RAG) chatbot that allows users to interact with a book PDF using natural language queries. The system uses vector embeddings to find relevant sections of the book and generates responses based on the content.

## Features
- PDF document ingestion and processing
- Vector embeddings for semantic search
- RAG-based question answering
- Integration with Google's Gemini LLM
- Streamlit-based web interface

## Installation
```bash
pip install -r requirements.txt
```

## Setup
1. Place your PDF book file in the root directory (rename to `book.pdf` or update the filename in the code)
2. Set up your Google API key for Gemini:
   ```bash
   export GOOGLE_API_KEY='your-api-key-here'
   ```
3. Run the ingestion script to process the PDF:
   ```bash
   python -m app.ingest
   ```

## Usage
Start the chatbot web interface:
```bash
streamlit run app/api.py
```

## Architecture
- `app/ingest.py`: PDF processing and vector store creation
- `app/embeddings.py`: Embedding generation and management
- `app/llm.py`: Language model integration
- `app/query.py`: Query processing and response generation
- `app/api.py`: Web interface using Streamlit
- `app/rag.py`: Core RAG functionality

## Technologies Used
- Python
- LangChain
- Google Gemini
- FAISS (Vector storage)
- Streamlit (Web interface)
- Sentence Transformers (Embeddings)

## License
MIT License
