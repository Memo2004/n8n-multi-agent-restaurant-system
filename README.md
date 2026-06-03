# AI Restaurant Assistant with RAG

An AI-powered restaurant customer support and order management system built using **n8n**, **Supabase**, **Cohere Embeddings**, **OpenRouter**, **Google Gemini**, and **Telegram Bot API**.

## Features

- 🤖 Multi-agent AI system
- 📚 Retrieval-Augmented Generation (RAG)
- 🔍 Semantic search using Supabase Vector Store
- 📱 Telegram chatbot integration
- 📝 Automated order management
- 🧠 Conversational memory
- 📄 Knowledge base ingestion from Google Drive PDFs

## Architecture

### Knowledge Base Workflow

```text
Google Drive
    ↓
PDF Extraction
    ↓
Text Splitting
    ↓
Cohere Embeddings
    ↓
Supabase Vector Store
```

### AI Assistant Workflow

```text
Telegram Bot
    ↓
AI Router
    ↓
├── Generalist Agent
├── Questions Expert (RAG)
└── Orders Expert
        ↓
   Google Sheets
```

## Tech Stack

- n8n
- Supabase Vector Database
- Cohere Embeddings
- OpenRouter
- Google Gemini
- Telegram Bot API
- Google Sheets
- Google Drive
- Python

## Use Cases

- Answer restaurant and menu questions
- Create customer orders
- Track order status
- Cancel orders
- Provide intelligent customer support

