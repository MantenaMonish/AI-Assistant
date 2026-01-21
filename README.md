# ContextAgent 

ContextAgent is an angent for document-based question answering using **Retrieval-Augmented Generation (RAG)**. It combines **FastAPI, LangChain, LLMs, and ChromaDB** to deliver accurate, context-aware answers grounded in your documents.

## Features
- 📄 Document ingestion (PDF, Docx, Markdown)
- 🔍 Semantic search with ChromaDB
- 🤖 RAG-based Q&A using LLMs (OpenAI or compatible)
- 🧠 Conversational memory (short-term & optional persistent)
- 🛠️ Multi-tool agents (summarization, extraction, transformation)
- 🐳 Docker-ready deployment
- 🧩 Modular and extensible architecture

## How It Works
1. Ingest documents and generate embeddings  
2. Store embeddings in ChromaDB  
3. Retrieve relevant context via semantic search  
4. Generate grounded answers with an LLM  
5. Preserve context for follow-up questions  

## Tech Stack
- FastAPI  
- LangChain  
- OpenAI / LLM-compatible providers  
- ChromaDB  
- Docker  

## Use Cases
- Enterprise knowledge bases  
- Research assistants  
- Customer support copilots  
- Personal document copilots  

## Getting Started
- Python 3.11+ or Docker  
- Set `OPENAI_API_KEY`  
- Run locally or via Docker Compose  
- Ingest documents and query via API  
