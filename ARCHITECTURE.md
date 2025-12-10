# UniPolicyQA System Architecture

## High-Level Overview

UniPolicyQA is a Retrieval-Augmented Generation (RAG) system that answers questions about university policy documents using 9 specialized agents coordinated through a FastAPI backend and React frontend.

---

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            USER INTERFACE                                │
│                     React + Vite + Tailwind CSS                          │
│                         (Port: 5173)                                     │
│                                                                          │
│  Features:                                                               │
│  • Document Upload (PDF/DOCX)                                           │
│  • Question Input                                                        │
│  • Answer Display (Summary + Detailed)                                  │
│  • Citations with Page Numbers                                          │
│  • Document Management (List/Delete)                                    │
│  • Confidence Scores                                                     │
└──────────────────────────────────┬───────────────────────────────────────┘
                                   │ HTTP REST API
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          FASTAPI BACKEND                                 │
│                         (Port: 8000)                                     │
│                                                                          │
│  Endpoints:                                                              │
│  • POST /upload          - Upload documents                             │
│  • POST /ask             - Ask questions                                │
│  • GET /documents        - List documents                               │
│  • DELETE /documents/:id - Delete documents                             │
│  • GET /health           - Health check                                 │
│                                                                          │
└───┬──────────────────────────────────────────────────────────────────┬──┘
    │                                                                   │
    │ Orchestrates 9 Agents                                            │
    │                                                                   │
┌───▼───────────────────────────────────────────────────────────────────▼──┐
│                         9-AGENT PIPELINE                                 │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  1. INGESTION AGENT                                             │    │
│  │     • Reads PDF/DOCX files                                      │    │
│  │     • Extracts text (PyMuPDF/python-docx)                       │    │
│  │     • OCR for scanned pages (Tesseract)                         │    │
│  │     • Metadata extraction (filename, page numbers)              │    │
│  │     Input:  File path                                           │    │
│  │     Output: {filename, pages: [{page_num, text}]}               │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                               ▼                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  2. CHUNKER AGENT                                               │    │
│  │     • Splits documents into chunks                              │    │
│  │     • LangChain RecursiveCharacterTextSplitter                  │    │
│  │     • Chunk size: 512 tokens, Overlap: 128 tokens               │    │
│  │     • Preserves metadata (page numbers, source)                 │    │
│  │     Input:  Document data                                       │    │
│  │     Output: [{chunk_id, text, metadata}]                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                               ▼                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  3. EMBEDDING AGENT                                             │    │
│  │     • Generates vector embeddings                               │    │
│  │     • Hugging Face Sentence Transformers                        │    │
│  │     • Model: all-MiniLM-L6-v2 (384 dimensions)                  │    │
│  │     • Batch processing for efficiency                           │    │
│  │     Input:  Text chunks                                         │    │
│  │     Output: [{chunk_id, text, embedding, metadata}]             │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                               ▼                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  4. VECTOR DATABASE AGENT                                       │    │
│  │     • Stores embeddings in ChromaDB                             │    │
│  │     • Cosine similarity search                                  │    │
│  │     • Metadata filtering                                        │    │
│  │     • Persistent storage in ./data/chroma_db                    │    │
│  │     Input:  Embedded chunks                                     │    │
│  │     Output: Vector collection                                   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                               ▼                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  5. QUERY PROCESSING AGENT                                      │    │
│  │     • Preprocesses user questions                               │    │
│  │     • Query expansion and reformulation                         │    │
│  │     • Stopword removal                                          │    │
│  │     • Normalization                                             │    │
│  │     Input:  Raw query string                                    │    │
│  │     Output: Processed query                                     │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                               ▼                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  6. RETRIEVER AGENT                                             │    │
│  │     • Semantic search for relevant chunks                       │    │
│  │     • Combines Embedding + VectorDB agents                      │    │
│  │     • Top-K retrieval (default: 7 chunks)                       │    │
│  │     • Formats context for LLM                                   │    │
│  │     Input:  User query                                          │    │
│  │     Output: [{chunk, score, metadata}]                          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                               ▼                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  7. ANSWER GENERATOR AGENT                                      │    │
│  │     • Generates answers using Google Gemini                     │    │
│  │     • Model: models/gemma-3-1b-it (FREE)                        │    │
│  │     • Prompt engineering for citation-backed answers            │    │
│  │     • Extracts summary and detailed answer                      │    │
│  │     • Formats citations with page numbers                       │    │
│  │     Input:  Query + Retrieved context                           │    │
│  │     Output: {answer, summary, citations}                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                               ▼                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  8. POLICY CHECKER AGENT                                        │    │
│  │     • Quality assurance checks                                  │    │
│  │     • Ambiguity detection                                       │    │
│  │     • Modal verb analysis (must vs may vs should)               │    │
│  │     • Contradiction checking                                    │    │
│  │     • Confidence scoring (0-100%)                               │    │
│  │     Input:  Generated answer + Retrieved chunks                 │    │
│  │     Output: {is_ambiguous, confidence, warnings}                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                               ▼                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  9. RESPONSE FORMATTER AGENT                                    │    │
│  │     • Formats final response                                    │    │
│  │     • Structures citations                                      │    │
│  │     • Adds metadata (timestamp, confidence)                     │    │
│  │     • JSON serialization                                        │    │
│  │     Input:  Answer + Policy check results                       │    │
│  │     Output: {answer, summary, citations, confidence, metadata}  │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         EXTERNAL SERVICES                                │
│                                                                          │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐     │
│  │  Google Gemini   │  │  Hugging Face    │  │  Tesseract OCR   │     │
│  │                  │  │                  │  │                  │     │
│  │  • LLM for QA    │  │  • Embeddings    │  │  • Scanned PDFs  │     │
│  │  • Model: gemma  │  │  • Model:        │  │  • Text extract  │     │
│  │    -3-1b-it      │  │    all-MiniLM    │  │                  │     │
│  │  • FREE tier     │  │    -L6-v2        │  │  • FREE/Open     │     │
│  │                  │  │  • FREE          │  │    Source        │     │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘     │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                         PERSISTENT STORAGE                               │
│                                                                          │
│  ./data/                                                                 │
│  ├── uploads/           - Uploaded PDF/DOCX files                       │
│  ├── chroma_db/         - Vector database (ChromaDB)                    │
│  └── logs/              - Application logs                              │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow Diagram

### Document Upload Flow
```
User Upload (PDF/DOCX)
       │
       ▼
┌─────────────────┐
│ FastAPI Endpoint│ POST /upload
│   (main.py)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Ingestion Agent │ Extract text + OCR
│ (Agent 1)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Chunker Agent   │ Split into chunks (512 tokens)
│ (Agent 2)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Embedding Agent │ Generate vectors (384-dim)
│ (Agent 3)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ VectorDB Agent  │ Store in ChromaDB
│ (Agent 4)       │
└────────┬────────┘
         │
         ▼
    Response: {document_id, filename, status}
```

### Question Answering Flow
```
User Question
       │
       ▼
┌─────────────────┐
│ FastAPI Endpoint│ POST /ask
│   (main.py)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Query Processor │ Preprocess query
│ (Agent 5)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Retriever Agent │ Semantic search (top-7)
│ (Agent 6)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Answer Generator│ Generate answer (Gemini)
│ (Agent 7)       │ + Extract summary
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Policy Checker  │ QA checks + Confidence
│ (Agent 8)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Response Format │ Format final response
│ (Agent 9)       │
└────────┬────────┘
         │
         ▼
    Response: {
      answer: "...",
      summary: "...",
      citations: [{page, text}],
      confidence: 85
    }
```

---

## Component Details

### Frontend (React + Vite)
**Technology Stack:**
- React 18
- Vite (build tool)
- Tailwind CSS (styling)
- Axios (HTTP client)

**Features:**
- Single Page Application (SPA)
- Responsive design
- Real-time feedback
- Document management UI
- Citation display with page references

**Files:**
- `frontend/src/App.jsx` - Main application component
- `frontend/index.html` - Entry point
- `frontend/vite.config.js` - Build configuration
- `frontend/tailwind.config.js` - Styling configuration

### Backend (FastAPI)
**Technology Stack:**
- FastAPI (async web framework)
- Pydantic (data validation)
- Uvicorn (ASGI server)
- Python 3.10+

**Features:**
- REST API with automatic OpenAPI docs
- CORS enabled for frontend communication
- File upload handling
- Async request processing
- Error handling and logging

**Files:**
- `main.py` - FastAPI application and endpoints
- `config.py` - Configuration management
- `.env` - Environment variables

### Agent System
**All agents are located in `agents/` directory:**

1. **ingestion_agent.py** - Document text extraction
2. **chunker_agent.py** - Text chunking with LangChain
3. **embedding_agent.py** - Vector embeddings (Hugging Face)
4. **vector_db_agent.py** - ChromaDB operations
5. **query_processor_agent.py** - Query preprocessing
6. **retriever_agent.py** - Semantic search
7. **answer_generator_agent.py** - LLM-based answer generation
8. **policy_checker_agent.py** - Quality assurance
9. **response_formatter_agent.py** - Response formatting

### External Dependencies
**FREE Services Only:**
- **Google Gemini API** (models/gemma-3-1b-it)
- **Hugging Face** (all-MiniLM-L6-v2)
- **Tesseract OCR** (open source)
- **ChromaDB** (open source)

---

## Deployment Architecture

### Docker Containerization

```
┌────────────────────────────────────────────┐
│         Docker Compose Orchestration        │
│                                             │
│  ┌────────────────┐  ┌──────────────────┐  │
│  │   Frontend     │  │    Backend       │  │
│  │   Container    │  │    Container     │  │
│  │                │  │                  │  │
│  │   Node 18      │  │   Python 3.10   │  │
│  │   Alpine       │  │   + Tesseract   │  │
│  │                │  │   + All Agents  │  │
│  │   Port: 5173   │  │   Port: 8000    │  │
│  └────────────────┘  └──────────────────┘  │
│         │                      │            │
│         └──────────┬───────────┘            │
│                    │                        │
│           ┌────────▼────────┐               │
│           │  Shared Network │               │
│           └─────────────────┘               │
│                    │                        │
│           ┌────────▼────────┐               │
│           │  Volume Mounts  │               │
│           │  ./data         │               │
│           │  ./.env         │               │
│           └─────────────────┘               │
│                                             │
└────────────────────────────────────────────┘
         │                    │
         ▼                    ▼
   Host: 5173           Host: 8000
   (Frontend)           (Backend API)
```

**Docker Files:**
- `Dockerfile` - Backend container definition
- `docker-compose.yml` - Multi-container setup
- `.dockerignore` - Build optimization

**Volumes (Persistent Storage):**
- `./data/uploads` - Uploaded documents
- `./data/chroma_db` - Vector database
- `./data/logs` - Application logs
- `./.env` - API keys and configuration

---

## Security Considerations

### API Key Management
- Google API key stored in `.env` (not committed to Git)
- Environment variable injection at runtime
- `.gitignore` includes `.env`

### File Upload Security
- File type validation (PDF/DOCX only)
- File size limits
- Sanitized filenames
- Isolated storage directory

### CORS Configuration
- Whitelist specific origins (localhost:3000, localhost:5173)
- No wildcard CORS in production

### Data Privacy
- Local processing (no external data storage)
- Vector database on local filesystem
- No data sent to third parties (except LLM API)

---

## Performance Characteristics

### Latency (Typical)
- **Document Upload:** 5-15 seconds (depends on size and OCR)
- **Question Answering:** 2-5 seconds (depends on retrieval + LLM)

### Scalability
- **Concurrent Users:** Limited by FastAPI (async handles ~100s)
- **Document Storage:** Limited by disk space
- **Vector Database:** ChromaDB scales to millions of vectors

### Optimization Strategies
- Batch embedding generation
- Caching for repeated queries
- Async processing in FastAPI
- Efficient chunking strategy (512 tokens)

---

## Technology Stack Summary

| Component          | Technology                  | Purpose                      |
|--------------------|-----------------------------|------------------------------|
| **Frontend**       | React + Vite + Tailwind     | User interface               |
| **Backend**        | FastAPI + Uvicorn           | REST API server              |
| **LLM**            | Google Gemini (gemma-3-1b-it) | Answer generation          |
| **Embeddings**     | Hugging Face Transformers   | Semantic search              |
| **Vector DB**      | ChromaDB                    | Vector storage/retrieval     |
| **Text Chunking**  | LangChain                   | Document splitting           |
| **PDF Processing** | PyMuPDF                     | Text extraction              |
| **OCR**            | Tesseract                   | Scanned document processing  |
| **Containerization**| Docker + Docker Compose    | Deployment                   |

---

## API Endpoints

### POST /upload
**Description:** Upload a policy document (PDF/DOCX)
**Request:** Multipart form-data with file
**Response:**
```json
{
  "document_id": "uuid",
  "filename": "policy.pdf",
  "chunks": 42,
  "status": "success"
}
```

### POST /ask
**Description:** Ask a question about uploaded policies
**Request:**
```json
{
  "query": "What is the attendance policy?"
}
```
**Response:**
```json
{
  "answer": "According to the policy...",
  "summary": "Students must maintain 75% attendance.",
  "citations": [
    {
      "page": 5,
      "text": "Students are required to maintain...",
      "document": "policy.pdf"
    }
  ],
  "confidence": 85,
  "metadata": {
    "timestamp": "2025-12-09T10:30:00Z",
    "chunks_retrieved": 7
  }
}
```

### GET /documents
**Description:** List all uploaded documents
**Response:**
```json
{
  "documents": [
    {
      "document_id": "uuid",
      "filename": "policy.pdf",
      "upload_time": "2025-12-09T10:00:00Z",
      "chunk_count": 42
    }
  ]
}
```

### DELETE /documents/{document_id}
**Description:** Delete a document and its vectors
**Response:**
```json
{
  "status": "deleted",
  "document_id": "uuid"
}
```

### GET /health
**Description:** Health check endpoint
**Response:**
```json
{
  "status": "healthy",
  "agents": ["ingestion", "chunker", "embedding", "vector_db", "query_processor", "retriever", "answer_generator", "policy_checker", "response_formatter"]
}
```

---

## Agent Interaction Matrix

| Agent               | Depends On              | Called By              | Output                    |
|---------------------|-------------------------|------------------------|---------------------------|
| Ingestion           | -                       | /upload endpoint       | Document data             |
| Chunker             | Ingestion               | /upload endpoint       | Text chunks               |
| Embedding           | Chunker                 | /upload, Retriever     | Vector embeddings         |
| VectorDB            | Embedding               | /upload, Retriever     | Stored vectors            |
| Query Processor     | -                       | /ask endpoint          | Processed query           |
| Retriever           | Query Proc, Embedding, VectorDB | /ask endpoint  | Relevant chunks           |
| Answer Generator    | Retriever               | /ask endpoint          | Generated answer          |
| Policy Checker      | Answer Gen, Retriever   | /ask endpoint          | Quality metrics           |
| Response Formatter  | Answer Gen, Policy Check | /ask endpoint         | Final formatted response  |

---

## File Structure

```
nlp_proj/
├── agents/
│   ├── __init__.py
│   ├── ingestion_agent.py          # Agent 1
│   ├── chunker_agent.py            # Agent 2
│   ├── embedding_agent.py          # Agent 3
│   ├── vector_db_agent.py          # Agent 4
│   ├── query_processor_agent.py    # Agent 5
│   ├── retriever_agent.py          # Agent 6
│   ├── answer_generator_agent.py   # Agent 7
│   ├── policy_checker_agent.py     # Agent 8
│   └── response_formatter_agent.py # Agent 9
├── frontend/
│   ├── src/
│   │   └── App.jsx
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
├── data/
│   ├── uploads/
│   ├── chroma_db/
│   └── logs/
├── main.py                         # FastAPI backend
├── config.py                       # Configuration
├── requirements.txt                # Python dependencies
├── .env                            # Environment variables
├── Dockerfile                      # Backend container
├── docker-compose.yml              # Multi-container setup
├── .dockerignore                   # Build optimization
├── DOCKER_GUIDE.md                 # Docker documentation
├── ARCHITECTURE.md                 # This file
└── README.md                       # Project overview
```

---

## Conclusion

UniPolicyQA implements a production-ready RAG system with:
- ✅ 9 specialized agents (all verified and working)
- ✅ 100% FREE services (Google Gemini, Hugging Face, ChromaDB)
- ✅ Docker containerization (Dockerfile + Docker Compose)
- ✅ REST API with FastAPI (auto-generated docs)
- ✅ Modern React frontend with Tailwind CSS
- ✅ Citation-backed answers with confidence scoring
- ✅ AI-generated summaries aligned with questions
- ✅ Document management (upload/list/delete)

This architecture fulfills all project requirements and demonstrates professional software engineering practices suitable for production deployment.
