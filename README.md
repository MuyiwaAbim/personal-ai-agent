# Personal AI Assistant

A personal AI assistant built with **Streamlit** and the **Google Gemini API**. It combines persistent conversation history, user-saved personal memory notes, and document-grounded answers via **Gemini File Search**.

## Features

- **Document Knowledge Base (File Search):** Upload `.pdf`, `.docx`, `.txt`, `.md`, `.json`, and `.csv` files from the sidebar. Documents are indexed into a persistent Gemini File Search store (`models/gemini-embedding-2`) and automatically used when answering questions.
- **Personal Memory Notes:** Save short facts or notes about yourself in the sidebar. Notes are stored locally and injected into every prompt as context.
- **Persistent Chat History:** Conversations and messages are saved locally in SQLite (`data/assistant.db`), with a **New Conversation** button to start fresh sessions.
- **Grounded System Prompt:** Configured to answer questions about your background, education, experience, projects, skills, goals, and preferences without inventing missing details.

## Project Structure

```text
personal-ai-agent/
├── main.py                       # Streamlit web UI entrypoint
├── backend/
│   ├── __init__.py
│   ├── config.py                 # Loads .env and initializes the Gemini client
│   ├── agent.py                  # Prompt assembly and Gemini Interactions API calls
│   ├── document_manager.py       # Gemini File Search store setup & document uploads
│   └── database.py               # SQLite initialization and conversation/note helpers
├── data/                         # Created/used at runtime (gitignored)
│   ├── assistant.db              # SQLite database for chats and personal notes
│   └── config.json               # Persisted Gemini File Search store ID
├── requirements.txt
└── .env                          # Environment variables (gitignored)
```

*(Note: `app.py` and `frontend/` currently exist as empty placeholders.)*

## Prerequisites

- Python 3.10+
- A Google Gemini API key

## Setup

1. **Create and activate a virtual environment**

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

2. **Install dependencies**

   The project imports `streamlit`, `google-genai`, and `python-dotenv`:

   ```bash
   pip install streamlit google-genai python-dotenv
   ```

3. **Configure environment variables**

   Create a `.env` file in the project root:

   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   # Optional: defaults to gemini-3.8-flash if omitted
   GEMINI_MODEL=gemini-3.8-flash
   ```

## Running the App

Start the Streamlit server from the project root:

```bash
streamlit run main.py
```

## How It Works

1. On startup, `main.py` initializes the SQLite database (`data/assistant.db`) and creates a conversation session.
2. Uploading documents via the sidebar calls `upload_document()` in `backend/document_manager.py`, which creates (or reuses) a Gemini File Search store saved in `data/config.json` and polls until indexing finishes.
3. Sending a chat message triggers `generate_response()` in `backend/agent.py`, which combines the system prompt, saved personal notes, conversation history, and the `file_search` tool (when a store exists) in a call to `client.interactions.create()`.
