## Frontend – React App

This folder will contain the **React frontend** for the RAG PDF chatbot.

The frontend is responsible for:

- Providing a **UI** to:
  - Upload PDFs to the backend.
  - Show ingestion status (e.g. pending, in progress, completed).
  - Chat with a selected document (or conversation).
- Talking to the backend through **HTTP APIs** (REST/JSON).
- Rendering responses and chat history in a user-friendly way.

---

## Structure (planned)

Once we scaffold the project, you can expect something like:

- **`src/`**:
  - `App.tsx` / `App.jsx`: main application component.
  - `components/`:
    - `UploadForm` (or similar): handles PDF upload UI.
    - `ChatWindow`: shows message history and input box.
  - `api/` or `lib/api.ts`:
    - Functions like `uploadDocument`, `startIngestion`, `sendMessage`, `getConversation`.
- **`public/`**:
  - Static assets and HTML template.

The exact file names may differ slightly depending on the tooling (Create React App, Vite, etc.), but the responsibilities will stay the same.

---

## How to recreate this folder from scratch

From an empty root folder:

1. Create the frontend directory:
   - `mkdir frontend`
2. Inside `frontend`, initialize a React project with your preferred tool, for example (Vite + TypeScript):
   - `cd frontend`
   - `npm create vite@latest . -- --template react-ts`
3. Install dependencies:
   - `npm install`
4. Run the dev server:
   - `npm run dev` (or `npm start`, depending on the tool).

We will choose specific tooling when we scaffold, then document the exact commands you need to run.

---

## Commands (to be filled in later)

Once the project is created, this section will list:

- How to start the dev server.
- How to build for production.
- How to configure the backend API base URL (e.g. via environment variables).

For now, this file just defines the frontend’s role and how we plan to structure it.

