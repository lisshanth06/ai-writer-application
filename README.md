# AI Writer Application

A Django app that helps users create writing projects, add sources (text, audio, web), and ask questions answered by an LLM using retrieved context.

## Tech Stack

- **Framework:** Django
- **AI Services:** OpenAI (embeddings, chat, transcription)
- **Vector Store:** Qdrant (local file mode)
- **Config:** `python-dotenv`

## Project Structure

- `models.py` — `Project` and `Source` models
- `views.py` — CRUD views for projects and sources
- `urls.py` — URL routing
- `rag.py` — retrieval-augmented generation logic
- `embeddings.py` — OpenAI text embeddings
- `vector_store.py` — Qdrant collection management
- `config.py` — environment configuration
- HTML templates for the UI

## Setup

1. Install requirements:
   ```bash
   pip install django openai qdrant-client python-dotenv
   ```
2. Create a `.env` file with:
   ```env
   OPENAI_API_KEY=your_key_here
   ```
3. Add this app to a Django project (`settings.py`, `manage.py`, migrations).
4. Run migrations and start the server.

## Features

- Project and source management
- Text, audio (transcribed), and web sources
- AI chat that answers from project context
- Vector-based similarity search

> **Note:** This repo is a Django app module. It needs a full Django project wrapper to run standalone.
