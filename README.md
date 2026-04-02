# AI PDF Chatbot

A chatbot that lets you ask questions about your PDF documents using Retrieval-Augmented Generation (RAG) with LangGraph and LangChain.

## Features

- **PDF Ingestion**: Upload and index PDF documents for retrieval
- **Smart Routing**: Automatically determines whether to retrieve from documents or answer directly
- **Chat Interface**: Next.js frontend for seamless conversation
- **Vector Storage**: ChromaDB for efficient document embedding and retrieval

## Tech Stack

- **Frontend**: Next.js, React, Tailwind CSS
- **Backend**: Node.js, TypeScript, LangGraph, LangChain
- **Database**: ChromaDB (vector store)
- **LLM**: OpenAI (configurable)

## Getting Started

### Prerequisites

- Node.js 18+
- OpenAI API key

### Installation

1. Clone the repository
2. Install dependencies:

```bash
# Install root dependencies
yarn install

# Install backend dependencies
cd backend && yarn install

# Install frontend dependencies
cd frontend && yarn install
```

### Configuration

1. Copy the example environment files:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

2. Configure your environment variables in `backend/.env`:

```
OPENAI_API_KEY=your_openai_api_key
```

### Running the Application

Start the LangGraph development server:

```bash
cd backend && yarn langgraph:dev
```

In a separate terminal, start the Next.js frontend:

```bash
cd frontend && yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Usage

1. Upload a PDF document using the chat interface
2. Wait for the document to be indexed
3. Ask questions about your document
4. The chatbot will retrieve relevant context and answer your questions

## Project Structure

```
├── backend/
│   └── src/
│       ├── ingestion_graph/     # PDF ingestion and indexing
│       ├── retrieval_graph/     # Question answering with RAG
│       └── shared/              # Shared utilities
├── frontend/
│   ├── app/                     # Next.js app router
│   ├── components/              # React components
│   └── lib/                     # LangGraph client utilities
```

## Scripts

### Backend

```bash
cd backend
yarn build          # Build TypeScript
yarn test           # Run tests
yarn demo           # Run demo script
yarn langgraph:dev  # Start LangGraph dev server
```

### Frontend

```bash
cd frontend
yarn dev        # Start development server
yarn build      # Build for production
yarn lint       # Run ESLint
```
