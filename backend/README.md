## Backend – ASP.NET Core Web API

This folder will contain the **.NET backend** for the RAG PDF chatbot.

The backend is responsible for:

- Exposing HTTP endpoints for:
  - Uploading/registering PDFs.
  - Triggering document ingestion.
  - Handling chat requests (question → answer).
- Talking to:
  - **MySQL** for structured data (documents, chunks, conversations, messages).
  - **Vector DB** (later) for semantic search on document chunks.
- Orchestrating the **RAG pipeline**:
  - Ingestion: PDF → text → chunks → embeddings → storage.
  - Query: question → retrieve relevant chunks → call LLM → return answer.

---

## Structure (planned)

Once we scaffold the project, you can expect a structure roughly like:

- **`Program.cs` / `Startup.cs`**: Entry point of the Web API, configures services, middleware, and routing.
- **`Controllers/` or `Endpoints/`**: HTTP endpoints (`/documents`, `/chat`, etc.).
- **`Domain/` or `Models/`**: Entity classes for EF Core (e.g. `Document`, `Chunk`, `Conversation`, `Message`).
- **`Data/`**:
  - `AppDbContext`: EF Core `DbContext` that maps entities to MySQL tables.
  - Migrations (if kept inside the project).
- **`Services/`**:
  - `DocumentIngestionService`: handles ingestion workflow.
  - `ChatService`: handles query-time workflow.
  - `IVectorStore` abstraction: hides vector DB details.

We’ll keep names clear and straightforward so you can connect each file to its responsibility.

---

## How to recreate this folder from scratch

From an empty root folder:

1. Create the backend directory:
   - `mkdir backend`
2. Inside `backend`, initialize an ASP.NET Core Web API project:
   - `cd backend`
   - `dotnet new webapi -n RAGChatBackend` (we will choose the exact name when we scaffold).
3. Open the generated project in your editor and:
   - Inspect `Program.cs` (or `Startup.cs`) to see how the app starts.
   - Look at the default controller (e.g. `WeatherForecastController`) and replace it with our own endpoints.

We will perform these steps (or a very similar variant) here and then document any differences.

---

## Commands (to be filled in later)

Once the project is created, this section will list:

- How to run the API locally.
- How to apply EF Core migrations to MySQL.
- How to run tests (if we add them).

For now, this file just defines the backend’s role and how we plan to structure it.

