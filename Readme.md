# 🔍 Elasticsearch RAG Chatbot

A lightweight **Retrieval-Augmented Generation (RAG)** chat assistant that uses **Elasticsearch** as a vector database and **OpenAI GPT-4o** for answer generation.

Built as a companion to the blog post: _"Building a Quick Chat Assistant Using Elasticsearch as a Vector DB"_

---

## 🏗️ Architecture

```
User Query
    ↓ embed (text-embedding-3-small)
Elasticsearch kNN Search  →  Top-K Document Chunks
    ↓
GPT-4o  →  Grounded Answer
```

### Project Structure

```
elasticsearch-rag-chatbot/
├── main.py          # Entry point — chat loop
├── ingest.py        # Embed & index documents into Elasticsearch
├── retriever.py     # kNN semantic search against Elasticsearch
├── generator.py     # LLM answer generation with retrieved context
├── es_client.py     # Elasticsearch client (Cloud or local)
├── requirements.txt
├── .env.example     # Template for environment variables
└── .gitignore
```

---

## ⚡ Quickstart

### 1. Clone the repo

```bash
git clone https://github.com/your-username/elasticsearch-rag-chatbot.git
cd elasticsearch-rag-chatbot
```

### 2. Set up a virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
cp .env.example .env
# Edit .env and fill in your API keys
```

You'll need:

- **OpenAI API key** — [platform.openai.com](https://platform.openai.com)
- **Elastic Cloud ID + API Key** — [cloud.elastic.co](https://cloud.elastic.co) (free trial available)
  - Or a local Elasticsearch instance at `http://localhost:9200`

### 5. Run the assistant

```bash
python main.py
```

This will index the sample documents and start the interactive chat loop.

---

## 🔧 Configuration

| Environment Variable | Description                 | Required   |
| -------------------- | --------------------------- | ---------- |
| `OPENAI_API_KEY`     | Your OpenAI API key         | ✅ Yes     |
| `ES_CLOUD_ID`        | Elastic Cloud deployment ID | Cloud only |
| `ES_API_KEY`         | Elastic Cloud API key       | Cloud only |
| `ES_URL`             | Local Elasticsearch URL     | Local only |

---

## 📦 Adding Your Own Documents

Edit `main.py` and replace the `sample_docs` list with your own content, or modify `ingest.py` to load documents from a file:

```python
# Example: Load from a text file
with open("my_docs.txt") as f:
    docs = [line.strip() for line in f if line.strip()]

index_documents(docs)
```

---

## 🚀 Extending the Project

- **Hybrid search** — Combine BM25 keyword search with kNN using Elasticsearch's Reciprocal Rank Fusion (RRF)
- **Chunking** — Use `tiktoken` to split large documents into token-aware chunks
- **UI** — Add a Streamlit or Gradio frontend
- **Elastic ML nodes** — Run the embedding model inside Elasticsearch for lower latency

---

## 📄 License

MIT License — feel free to use, modify, and share.
