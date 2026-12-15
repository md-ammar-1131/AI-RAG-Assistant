# AI Knowledge Assistant — RAG-Based Document Question Answering

An AI-powered document assistant that allows users to upload PDF, TXT, and Markdown files and ask questions in natural language. Uses Retrieval-Augmented Generation (RAG) to generate answers grounded in retrieved document chunks, with page-level citations and similarity scores.

**Tech Stack:** Python · FastAPI · Sentence Transformers · FAISS · OpenAI-Compatible LLM API · Flutter · BLoC/Cubit · Clean Architecture

## Features

- Multi-format document upload (PDF, TXT, Markdown).
- Transformer-based semantic embeddings using MiniLM.
- FAISS-powered vector similarity search.
- Context-grounded LLM responses.
- Page-level citations and similarity scores.
- Conversation-aware follow-up question rewriting.
- Similarity threshold-based hallucination guard.
- Persistent vector index and metadata storage.
- Modular FastAPI backend architecture.
- Flutter frontend using BLoC/Cubit and Clean Architecture.
- Optional hybrid retrieval using BM25 and Reciprocal Rank Fusion.

## Problem Statement

LLMs do not inherently have access to private documents and can hallucinate when information is unavailable. Fine-tuning for every new document collection is expensive and difficult to maintain.

This project solves the problem using RAG. The LLM remains frozen while relevant document chunks are retrieved and provided as context at inference time.

This makes the system:

- **Grounded:** Answers rely on retrieved document evidence.
- **Updatable:** Documents can be uploaded or deleted without retraining.
- **Verifiable:** Responses include source references.
- **Cost-efficient:** Avoids unnecessary model calls when relevant context is unavailable.

## System Architecture

```text
                 Flutter Client
                       |
                    REST API
                       |
                 FastAPI Backend
                       |
          +------------+-------------+
          |            |             |
     Document      Embedding      RAG Engine
      Parser         Model            |
          |            |              |
          v            v              |
      Text Chunks  Transformer        |
                   Embeddings         |
          |            |              |
          +------------+              |
                       v              |
                  FAISS Index         |
                       |              |
                   Retrieval <--------+
                       |
                 Context Builder
                       |
                    LLM API
                       |
                       v
               Answer + Citations
```

## How It Works

### 1. Document Ingestion

**Endpoint:** `POST /documents/upload`

```text
Upload
  → Validate
  → Extract text page by page (PyPDF)
  → Clean text
  → Sentence-aware chunking
  → Add chunk overlap
  → Generate MiniLM embeddings
  → Store vectors in FAISS
  → Persist index and metadata
```

### 2. Question Answering

**Endpoint:** `POST /chat`

```text
Question + Conversation History
              |
        Query Rewriting
              |
        Query Embedding
              |
        FAISS Top-K Search
              |
       Similarity Threshold
              |
        Context Building
              |
         Grounded Prompt
              |
          LLM Generation
              |
       Answer + Citations
```

If no retrieved chunk passes the similarity threshold, the LLM is not called. The application informs the user that the information could not be found in the uploaded documents.

## Project Structure

```text
AI-RAG-Assistant/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── deps.py
│   │   ├── exceptions.py
│   │   ├── api/
│   │   │   ├── documents.py
│   │   │   └── chat.py
│   │   ├── services/
│   │   │   ├── document_service.py
│   │   │   ├── embedding_service.py
│   │   │   ├── vector_store.py
│   │   │   ├── llm_service.py
│   │   │   └── rag_service.py
│   │   ├── models/
│   │   │   └── schemas.py
│   │   └── utils/
│   │       ├── pdf_loader.py
│   │       └── chunker.py
│   │
│   ├── data/
│   │   ├── documents/
│   │   └── vector_store/
│   ├── tests/
│   ├── scripts/
│   │   └── benchmark.py
│   ├── requirements.txt
│   └── .env.example
│
├── flutter_app/
│   ├── lib/
│   │   ├── core/
│   │   ├── features/
│   │   │   ├── documents/
│   │   │   │   ├── data/
│   │   │   │   ├── domain/
│   │   │   │   └── presentation/
│   │   │   └── chat/
│   │   │       ├── data/
│   │   │       ├── domain/
│   │   │       └── presentation/
│   │   └── main.dart
│   └── pubspec.yaml
│
├── docs/
│   ├── INTERVIEW_QA.md
│   └── RESUME_BULLETS.md
│
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.10+
- Flutter 3.22+
- Dart SDK
- Git
- API key from an OpenAI-compatible LLM provider

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/AI-RAG-Assistant.git
cd AI-RAG-Assistant
```

### 2. Backend Setup

```bash
cd backend

python -m venv .venv
```

Activate the environment.

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux/macOS:**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure environment variables:

```bash
cp .env.example .env
```

Add your LLM API key and model configuration to `.env`.

Start the backend:

```bash
uvicorn app.main:app --reload
```

Backend URLs:

- API: http://localhost:8000
- Swagger UI: http://localhost:8000/docs
- Health Check: http://localhost:8000/health

The first startup downloads the embedding model (approximately 90 MB).

### 3. Flutter Setup

Open another terminal:

```bash
cd flutter_app

flutter pub get

flutter run
```

If platform folders are missing, generate them:

```bash
flutter create . --project-name ai_knowledge_assistant --platforms=android,ios,web,windows,macos,linux
```

For Android emulators, the API base URL is:

```text
http://10.0.2.2:8000
```

For physical devices:

```bash
flutter run --dart-define=API_BASE_URL=http://YOUR_LAN_IP:8000
```

## Environment Variables

Configure `backend/.env`:

| Variable | Default | Description |
|---|---|---|
| `LLM_API_KEY` | Required | LLM provider API key |
| `LLM_MODEL` | `gpt-4o-mini` | Model name |
| `LLM_BASE_URL` | OpenAI | OpenAI-compatible endpoint |
| `EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | Embedding model |
| `CHUNK_SIZE` | `200` | Words per chunk |
| `CHUNK_OVERLAP` | `40` | Overlapping words |
| `TOP_K` | `5` | Retrieved chunks |
| `MIN_SIMILARITY` | `0.2` | Minimum similarity threshold |
| `HYBRID_SEARCH` | `false` | Enable hybrid retrieval |

Supported providers include OpenAI, Groq, OpenRouter, Gemini-compatible APIs, and compatible local endpoints such as Ollama and vLLM.

**Never commit `.env` files or API credentials to GitHub.**

## REST API Reference

| Method | Endpoint | Description |
|---|---|---|
| POST | `/documents/upload` | Upload a document |
| GET | `/documents` | List uploaded documents |
| GET | `/documents/{id}` | Retrieve document details |
| DELETE | `/documents/{id}` | Delete document and vectors |
| POST | `/chat` | Ask questions about documents |
| GET | `/health` | Backend health check |

### Example Requests

Upload a PDF:

```bash
curl -X POST http://localhost:8000/documents/upload \
  -F "file=@Operating_Systems_Notes.pdf"
```

Ask a question:

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"question":"What is virtual memory?"}'
```

## Technical Concepts

### Transformer Embeddings

Uses `all-MiniLM-L6-v2` from Sentence Transformers to convert text into 384-dimensional dense vectors. Semantically similar text can be retrieved even when exact keywords differ.

### Cosine Similarity

Embeddings are L2-normalized, allowing inner product search to calculate cosine similarity.

```text
Cosine Similarity(A, B) = A · B
```

### FAISS Vector Store

Uses:

```text
IndexIDMap2(IndexFlatIP)
```

Provides exact similarity search, custom chunk IDs, and deletion by ID.

The index is loaded once during startup and persisted after updates.

### Chunking and Overlap

Documents are split into approximately 200-word sentence-aware chunks with 40-word overlap to preserve contextual continuity.

The chunk size is intentionally kept small because MiniLM has a limited input token context.

### Conversation-Aware Retrieval

Follow-up questions are rewritten into standalone queries before retrieval.

Example:

```text
Previous Question:
What is virtual memory?

Follow-up:
What are its advantages?

Rewritten Query:
What are the advantages of virtual memory?
```

Conversation history helps resolve references, while retrieved document context remains the source of factual information.

### Hybrid Search

Optional hybrid retrieval combines semantic vector search with BM25 keyword search using Reciprocal Rank Fusion (RRF).

## Testing and Benchmarking

Run backend tests:

```bash
cd backend
pytest
```

Run retrieval benchmarks:

```bash
python scripts/benchmark.py \
  --file path/to/document.pdf \
  --eval scripts/eval_example.json
```

## Screenshots

| Home Screen | Chat Interface | Document Details |
|---|---|---|
| Add screenshot | Add screenshot | Add screenshot |

## Limitations and Future Improvements

- Add OCR support for scanned PDFs.
- Introduce background processing for large document uploads.
- Implement authentication and per-user document collections.
- Explore HNSW, IVF-PQ, Qdrant, and pgvector for scalable retrieval.
- Add cross-encoder reranking.
- Implement streaming responses using Server-Sent Events (SSE).
- Integrate RAGAS for retrieval and generation evaluation.

## Interview Preparation

- [Interview Questions and Answers](docs/INTERVIEW_QA.md)
- [Resume Project Highlights](docs/RESUME_BULLETS.md)

## Author

**Md Ammar**  
B.Tech Computer Science and Engineering  
IIT Ropar

---

*Built to explore Retrieval-Augmented Generation, Transformer embeddings, vector search, backend engineering, and clean mobile application architecture.*
