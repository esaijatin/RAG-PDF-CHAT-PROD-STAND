## Infra – Databases and Services

This folder will contain **infrastructure configuration** for the RAG PDF chatbot.

The infra layer is responsible for:

- Providing a **MySQL** database instance for:
  - Documents and chunks metadata.
  - Conversations and messages.
- Later, providing a **vector database** (or similar) for:
  - Storing embeddings of document chunks.
  - Performing similarity search during queries.
- Defining how to run these services locally (and possibly in simple deployments) using **Docker**.

---

## Structure (planned)

You can expect to see files like:

- **`docker-compose.yml`**:
  - Defines services such as:
    - `mysql`: MySQL database for metadata.
    - `vector-db`: placeholder (e.g. Qdrant) for embeddings (later).
  - Sets up ports, volumes, and environment variables.
- **`.env` or `.env.example`**:
  - Example environment variables for DB credentials (non-secret defaults for local dev).
- **Additional scripts/config** as needed:
  - SQL initialization scripts if required.
  - Helper scripts for resetting local data.

---

## How to recreate this folder from scratch

From an empty root folder:

1. Create the infra directory:
   - `mkdir infra`
2. Inside `infra`, create a `docker-compose.yml` that defines at least a MySQL service, for example:
   - MySQL image (e.g. `mysql:8`).
   - Environment variables for root password, database name, etc.
   - A volume for data persistence.
   - A port mapping (e.g. host `3306` → container `3306`).
3. Optionally, define a second service for a vector DB (e.g. Qdrant) once we’re ready to integrate it.

We will create a concrete `docker-compose.yml` here and document each setting so you understand what it does.

---

## Commands (to be filled in later)

Once the infra files are in place, this section will list:

- How to start all services:
  - `docker-compose up` (or `docker compose up`) from the `infra/` directory.
- How to stop and remove the containers.
- How to reset data if needed.

For now, this file just defines the infra’s role and what we plan to put here.

