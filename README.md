# 📄 Doc Ingestion Pipeline

[![Live Demo](https://img.shields.io/badge/Live%20Demo-doc--ingestion--pipeline.vercel.app-00e5ff?style=for-the-badge&logo=vercel&logoColor=black)](https://doc-ingestion-pipeline.vercel.app) [![Built by Ramon Cortez](https://img.shields.io/badge/Built%20by-Ramon%20Cortez-00ff9d?style=for-the-badge)](https://linkedin.com/in/ramon-cortez-a227a2112)

**Turn messy files into structured, token-ready data for downstream LLM pipelines.**

🔗 **[Live Demo →](https://doc-ingestion-pipeline.vercel.app)**

> Deployed at `doc-ingestion-pipeline.vercel.app`

---

## What It Does

Parsers and connectors that handle PDFs, CSVs, REST APIs, and raw text — producing clean, normalized JSON output ready for any LLM or vector pipeline.

```
Input (PDF / CSV / API / TXT / JSON)
  → Parse & Extract
  → Clean & Chunk
  → Enrich & Tag
  → Normalized JSON Output
```

---

## Pipeline Stages

| Stage | Description |
|-------|-------------|
| **Ingest** | Accepts PDF, CSV, REST API, TXT, HTML, JSON, XML |
| **Parse** | Extracts text, tables, and structured content |
| **Clean** | Deduplicates, strips noise, normalizes whitespace |
| **Chunk** | Splits into token-sized segments for LLM context windows |
| **Enrich** | Auto-tags with topic classification |
| **Output** | Emits normalized JSON with schema below |

---

## Output Schema

```json
{
  "doc_id": "doc_a3f8b2c1",
  "source_type": "pdf",
  "source_file": "quarterly_report.pdf",
  "token_count": 4820,
  "chunk_count": 18,
  "clean_rate": 0.93,
  "parse_ms": 312,
  "tags": ["finance", "reporting", "operations"],
  "chunks": [
    { "index": 0, "tokens": 384, "text": "..." },
    { "index": 1, "tokens": 401, "text": "..." }
  ],
  "metadata": {
    "ingested_at": "2026-12-06T23:00:00.000Z",
    "pipeline_version": "1.0.0"
  }
}
```

---

## Supported Input Formats

- **PDF** — text extraction + table parsing
- **CSV** — row-by-row structured parsing
- **REST API** — JSON response normalization
- **TXT / MD** — plain text chunking
- **HTML** — web scrape to clean text
- **JSON / XML** — structured field extraction

---

## Features

- Zero-dependency core (pure Python standard library for parsing)
- Token yield tracking per source type
- Configurable chunk size (default: 512 tokens)
- Noise removal: headers, footers, page numbers, boilerplate
- Auto-classification tagging for downstream filtering
- Live ingestion dashboard (see demo)

---

## Architecture

```
┌────────────────────────────────────────────────────┐
│                  Ingestion Layer                   │
│  PDFParser  │  CSVParser  │  APIConnector  │  TXT  │
└──────────────────────┬─────────────────────────────┘
                       │
           ┌───────────▼───────────┐
           │    Normalization Core  │
           │  Clean · Chunk · Tag   │
           └───────────┬───────────┘
                       │
           ┌───────────▼───────────┐
           │    JSON Output Layer   │
           │  Schema · Metadata     │
           └───────────────────────┘
```

---

## Use Cases

- Pre-processing documents for RAG pipelines
- Feeding structured data into agent workflows
- Batch document analysis for LLM summarization
- ETL preprocessing for vector databases (Pinecone, Weaviate, Chroma)

---

## Built With

- Pure HTML / JavaScript — zero frameworks
- Designed for integration with Python-based LLM pipelines
- Compatible with LangChain, LlamaIndex, and custom agent stacks

---

## Author

**Ramon Cortez** — AI Architect  
[LinkedIn](https://linkedin.com/in/ramon-cortez-a227a2112) · San Diego, CA
