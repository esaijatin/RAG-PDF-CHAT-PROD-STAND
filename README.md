## RAG PDF Chatbot – Monorepo

This project is a small end-to-end RAG (Retrieval-Augmented Generation) chatbot for PDFs. You can upload PDFs, ingest them into a vector store, and then chat with them through a web UI.

At a high level, the system has three layers:

- **Frontend (`frontend/`)**: React app for uploading PDFs and chatting.
- **Backend (`backend/`)**: ASP.NET Core Web API that exposes endpoints, orchestrates RAG, and talks to the databases.
- **Infra (`infra/`)**: Database and infra configuration (e.g. MySQL via Docker).

This `README.md` gives you the big-picture view. Each subfolder has its own `README.md` with more details and commands.

---

## Repository structure

At the root of the repo:

- **`backend/`**: .NET Web API (document ingestion, chat, RAG orchestration).
- **`frontend/`**: React app (upload UI, chat interface).
- **`infra/`**: Infrastructure scripts and configuration (e.g. `docker-compose.yml` for MySQL and later vector DB).
- **`README.md`**: You are here – project overview and how everything fits together.

We’ll keep the structure simple so you can rebuild it from scratch:

1. Create the three folders: `backend`, `frontend`, `infra`.
2. Initialize the .NET backend inside `backend/`.
3. Initialize the React app inside `frontend/`.
4. Add infra files (like `docker-compose.yml`) inside `infra/`.

---

## High-level architecture

- **Frontend**
  - Single-page React app.
  - Talks to the backend via HTTP (REST/JSON).
  - Main views:
    - PDF upload + status.
    - Chat interface bound to a selected document (or conversation).

- **Backend**
  - ASP.NET Core Web API.
  - Exposes endpoints to:
    - Upload/register PDFs.
    - Trigger ingestion (parse → chunk → embed → store).
    - Handle chat requests (RAG pipeline).
  - Uses:
    - **MySQL** for metadata (documents, chunks, conversations, messages).
    - **Vector DB** (later) for semantic search over chunks.

- **RAG flow (conceptual for now)**
  1. **Ingestion**:
     - Take a PDF.
     - Extract text and split into chunks.
     - Generate embeddings for each chunk.
     - Store chunks + embeddings (MySQL + vector DB).
  2. **Query**:
     - User asks a question about a PDF.
     - Backend finds similar chunks in the vector DB.
     - Backend builds a prompt with those chunks and calls an LLM.
     - LLM returns an answer; backend returns it to the frontend and stores history in MySQL.

At first we will mock some of these steps so you can see the whole flow without needing a real model/vector DB immediately.

---

## Development workflow (high-level)

We will refine this as we build, but the typical workflow will look like:

1. **Start infra** (MySQL, etc.) from the `infra/` folder, e.g.:
   - `docker-compose up` (once we add a `docker-compose.yml`).
2. **Run the backend** from the `backend/` folder:
   - `dotnet run` (after we scaffold the API).
3. **Run the frontend** from the `frontend/` folder:
   - `npm install` (once) and `npm start` (or similar, depending on tooling).

The frontend will be configured to talk to the backend at a certain base URL (e.g. `http://localhost:5000`), and both will expect MySQL to be up.

---

## Documentation layout

To make the project easy to understand and replicate:

- **Root `README.md` (this file)**: Big-picture architecture, folders, overall dev workflow.
- **`backend/README.md`**: Details about the .NET API – structure, main services, endpoints, and commands.
- **`frontend/README.md`**: Details about the React app – component layout, routing (if any), and commands.
- **`infra/README.md`**: Details about MySQL, Docker setup, and environment variables.

As we build, we will keep these READMEs updated so you can follow step-by-step.

---

## Next steps in this project

1. Create the `backend/`, `frontend/`, and `infra/` folders.
2. Add initial `README.md` files inside each of them describing their role.
3. Scaffold the backend API (ASP.NET Core Web API) and get a simple health check running.
4. Scaffold the frontend app (React) and get a basic page that can call the health check.
5. Add MySQL infra via Docker and connect it to the backend.

Each of these steps will be explained so you can recreate them from an empty directory.

