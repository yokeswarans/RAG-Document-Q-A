# RAG Document Q&A

A Streamlit app that answers questions about research papers using Retrieval-Augmented Generation (RAG). PDFs in the `research_papers/` folder are split into chunks, embedded with OpenAI embeddings, stored in a FAISS vector store, and queried with a Groq-hosted LLM (`openai/gpt-oss-20b`) via LangChain.

## Demo

![RAG Document Q&A demo answering "What is attention in transformers"](assets/demo.png)

## Features

- Loads every PDF in `research_papers/`
- Splits documents into overlapping chunks (1000 chars, 200 overlap)
- Builds a FAISS vector database with OpenAI embeddings
- Answers questions using only the retrieved context
- Shows the matching document chunks in a "Document similarity search" expander

## Requirements

- Python 3.10+
- A [Groq API key](https://console.groq.com/keys)
- An [OpenAI API key](https://platform.openai.com/api-keys) (for embeddings)

Install dependencies:

```bash
pip install streamlit python-dotenv langchain-classic langchain-core langchain-community langchain-openai langchain-groq langchain-text-splitters faiss-cpu pypdf
```

## Setup

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_openai_api_key
```

`.env` is listed in `.gitignore`, so your keys are never committed.

Put the PDFs you want to query in the `research_papers/` folder (the repo includes `Attention.pdf`, "Attention Is All You Need").

## Usage

```bash
streamlit run app.py
```

1. Click **Document Embedding** to build the vector database.
2. Type a question about the papers in the text box.
3. Read the answer, and expand **Document similarity search** to see the source chunks.

## Project Structure

```
.
├── app.py              # Streamlit RAG app
├── assets/demo.png     # App screenshot
├── research_papers/    # PDFs to query
├── .env                # API keys (not committed)
├── .gitignore
└── README.md
```
