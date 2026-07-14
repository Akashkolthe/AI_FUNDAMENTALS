# AI Fundamentals

Hands-on projects exploring core LLM engineering: LLM API calls, embeddings, Retrieval-Augmented Generation (RAG), prompt engineering, structured outputs, and tool-using agents.

Built with **LangChain**, the **OpenAI API**, **Chroma** (vector store), and **Pydantic** in Python.

## What's inside
- **`CH_LLMs/`** — LLM API calls and text embeddings (OpenAI).
- **`CH-2_RAG/`** — a working RAG pipeline: PDF ingestion (PyPDFLoader) → chunking (RecursiveCharacterTextSplitter) → OpenAI embeddings → Chroma vector store → retrieval → `ChatOpenAI` generation.
- **`CH-2_RAG/CH-3 Prompt Engineering/`** — prompt templates and structured (Pydantic) outputs.
- **`CH-2_RAG/CH-4 _Agents/`** — a ReAct tool-using agent (LangChain tools, arxiv lookup).

## Setup
```bash
# Python 3.12+
pip install -r requirements.txt        # or: uv sync
cp ".env example" .env                  # add your OPENAI_API_KEY
```
Then open the notebooks in `CH_LLMs/` and `CH-2_RAG/` and run top to bottom.

## Note
Self-directed learning project. Do not commit real API keys — keep them in `.env` (gitignored).
