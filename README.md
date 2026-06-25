# document-analyser

RAG (Retrieval-Augmented Generation) pipeline for intelligent document Q&A. Upload documents and query them using natural language powered by LlamaIndex and Azure OpenAI.

Built by [Yug Solutions Ltd](https://yugsolutions.co.uk).

## Stack

| Layer | Technology |
|-------|-----------|
| RAG Framework | LlamaIndex |
| LLM | Azure OpenAI |
| Vector Store | Chroma DB |
| Frontend | Streamlit |
| Embeddings | Azure OpenAI text-embedding-ada-002 |

## Features

- Upload PDFs, Word docs, and text files
- Automatic chunking and vector indexing
- Natural language Q&A over document content
- Source citation with page references
- Multi-document support

## Setup

```bash
pip install -r requirements.txt
streamlit run app.py
`````n
## Status

In development.

## Licence

Private — © 2026 Yug Solutions Ltd. All rights reserved.
