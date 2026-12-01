# Readify

[![Next.js](https://img.shields.io/badge/Frontend-Next.js%2014-black?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MongoDB](https://img.shields.io/badge/DB-MongoDB%20Atlas%20Vector%20Search-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![Gemini](https://img.shields.io/badge/LLM-Gemini%202.5%20Flash-4285F4?logo=google&logoColor=white)](https://aistudio.google.com/)

A RAG pipeline for document Q&A. Upload PDFs, DOCX, TXT, or Markdown files; ask questions in natural language; get cited answers that reference the specific source and page.

![Readify Home Screen](docs-media/Home.png)

![Readify Demo](docs-media/Readify_demo%20-%20Made%20with%20Clipchamp.gif)

---

## How It Works

The pipeline has two distinct stages: ingestion and query.

**Ingestion:** Uploaded documents are chunked, embedded with Google's `text-embedding-004`, and stored in MongoDB Atlas with vector + metadata fields. Each document is tagged with a session ID so data stays isolated per user session.

**Query:** The user's question is embedded and used for vector similarity search against the session's documents. Retrieved chunks are passed to Gemini 2.5 Flash with a prompt that requires the model to cite its sources. Responses include the source filename and page number for every claim.

Architecture detail: [ARCHITECTURE.md](ARCHITECTURE.md) · Technical decisions: [TECHNICAL_STRATEGY.md](TECHNICAL_STRATEGY.md)

![Architecture](docs-media/Architecture.png)

---

## Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14, Tailwind CSS, Framer Motion |
| Backend | FastAPI, LangChain, PyMongo |
| Vector DB | MongoDB Atlas Vector Search |
| Embeddings | Google `text-embedding-004` (768 dims) |
| LLM | Gemini 2.5 Flash |

---

## Setup

**Prerequisites:** Node.js 18+, Python 3.10+, MongoDB Atlas cluster

```bash
git clone https://github.com/pranavsinghpatil/Readify.git
cd Readify

# Backend
pip install -r backend/requirements.txt

# Frontend
cd frontend && npm install && cd ..
```

Create `backend/.env` from `backend/.env.example`:
```env
GOOGLE_API_KEY=your_key_here
MONGODB_URI=your_mongodb_atlas_uri
DB_NAME=readify_db
COLLECTION_NAME=documents
```

**MongoDB Atlas Search Index** — create a Search Index named `vector_index` on your collection:
```json
{
  "fields": [
    { "type": "vector", "path": "embedding", "numDimensions": 768, "similarity": "cosine" },
    { "type": "filter", "path": "session_id" },
    { "type": "filter", "path": "source" }
  ]
}
```

**Launch:**
```powershell
.\launch.bat
```
Or start `uvicorn backend.main:app --reload` and `npm run dev` in separate terminals.

---

## Limitations

- Session isolation is in-memory only — uploaded documents do not persist across server restarts.
- Chunk size and overlap are fixed at ingestion time; there is no dynamic re-chunking.
- Vector search accuracy depends on `text-embedding-004`; domain-specific documents with heavy jargon may see degraded retrieval.
- No streaming — answers are returned after the full LLM call completes.
