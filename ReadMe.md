Agentic AI Question Generator — Prototype

Overview
- This repository contains a working prototype of the "Agentic AI-based Question Generator Using Retrieval-Augmented Generation" described in the provided PDF. The delivered prototype implements the RAG pipeline end-to-end (resource ingestion → chunking → embeddings → retrieval → LLM generation) and stores artifacts for reproducible inspection.

Core functionality
- Upload syllabus/textbook/sample PDFs (or plain text) and extract text into searchable chunks.
- Compute embeddings for chunks with Sentence-Transformers and store them in MongoDB for fast retrieval.
- Retrieve context using embedding similarity and generate descriptive, syllabus-aligned question papers via the GROQ LLM (or a safe fallback when GROQ is unreachable).
- Save generated papers in the database for later review and display them in the admin UI.

Key files and locations
- Django app: `users/`
  - Models: `users/models.py` (Resource, DocumentChunk, GeneratedPaper, Question)
  - Views: `users/views.py` (resource upload, generation, listing)
  - GROQ client: `users/groq_client.py`
  - Embeddings: `users/embeddings.py` (uses `sentence-transformers` and `pymongo`)
  - Management commands: `manage.py generate_sample` and `manage.py index_embeddings`
- Templates: `assets/templates/users/` (ResourceUpload.html, GeneratePaper.html, GeneratedPapers.html, GeneratedPaperDetail.html)
- Styles: `assets/static/css/style.css` (modernized look & feel)
- Sample PDF used: `5.Agentic AI-based Question Generator Using Retrieval-Augmente.pdf`

System configuration
- MongoDB (local):

  Connection URI: "mongodb://localhost:27017"

  Database name: `AgenAIQuestions`

  Collection used: `embeddings` (one document per chunk storing `resource_id`, `chunk_id`, `text`, and `vector`)

- GROQ / LLM: configured in `AgenticAIbasedQuestion/settings.py` using `GROQ_API_KEY` and `GROQ_MODEL`. The system handles unreachable LLM endpoints by saving fallback content, so the pipeline remains demonstrable offline.

Setup (local)
1. Ensure Python 3.11+, local MongoDB is installed and running at `mongodb://localhost:27017`.
2. Create a virtual environment and install dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

3. Apply migrations:

```bash
python manage.py migrate
```

4. (Index embeddings) After uploading resources you can compute and store embeddings in MongoDB with:

```bash
python manage.py index_embeddings
```

5. Start the server:

```bash
python manage.py runserver
```

6. UI endpoints:
- Upload resources: `http://127.0.0.1:8000/resources/upload/`
- Generate paper: `http://127.0.0.1:8000/rag/generate/`
- View generated papers: `http://127.0.0.1:8000/rag/papers/`

LLM input (what the system sends to the LLM)
- The LLM receives a structured instruction that includes:
  - A short instruction describing the expected output (generate a university-level descriptive question paper aligned to Bloom's taxonomy and course outcomes).
  - Marks distribution (user-provided string such as `3x10, 2x5`).
  - Retrieved context: the most relevant chunk texts concatenated with separators.
  - A title and any optional `course_code` or prompt keywords.

Example input (concise):

"You are to generate a university-level descriptive question paper aligned with Bloom's taxonomy and course outcomes. Use the provided context from syllabus/textbook/sample to craft unit-wise questions. Include marks and suggested Bloom level in brackets. Marks distribution: 3x10,2x5. Context: <chunk1> --- <chunk2> --- <chunk3>. Generate the question paper titled: Advanced RAG Concepts."

Expected LLM output (prototype)
- Human-readable question paper with sections/units and numbered descriptive questions. Each question SHOULD include:
  - Marks in parentheses, e.g. `(10 marks)`.
  - Bloom level suggestion in brackets, e.g. `[Analyze]` or `[Evaluate]`.
  - Optional short guidance or expected answer outline (if present).

Example output snippet:

Unit 1: Foundations
1. Explain the Retrieval-Augmented Generation workflow and discuss its advantages over plain LLM generation. (10 marks) [Understand]
2. Given a syllabus excerpt, design three descriptive questions that test `Analyze` and `Evaluate` levels. (10 marks) [Analyze]

Stored artifact format
- Generated papers are saved in the `GeneratedPaper` model with fields:
  - `title`, `prompt`, `content`, `created_at`
- If required, the content can be parsed to populate `Question` records with `marks` and `bloom_level` (this is an optional enhancement the project can include).

Deliverable checklist
- [x] Upload & extract PDFs
- [x] Chunking & storage
- [x] Embeddings stored in MongoDB (`AgenAIQuestions.embeddings`)
- [x] Retrieval using embeddings (fallback heuristic available)
- [x] Generation via GROQ client (fallback supported)
- [x] Admin pages to inspect generated results

Next suggestions (pick one)
- Parse generated output into `Question` records (automatically extract marks and Bloom level).
- Add an export button to download generated papers as PDF/Word for submission.
- Produce a short project report (2 pages) summarizing approach, experiments, and usage notes.

If you want me to proceed with any of the next suggestions, tell me which one and I'll implement it.
