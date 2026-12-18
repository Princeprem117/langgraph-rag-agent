# langgraph-rag-agent

A conversational AI agent that uses Retrieval-Augmented Generation (RAG) with LangGraph to answer questions about stock market performance in 2024.

## Overview

This project implements an intelligent Q&A agent that:

- Loads and processes PDF documents for knowledge extraction
- Uses ChromaDB as a vector database for semantic search
- Employs LangGraph for building a stateful, conditional agent workflow
- Leverages HuggingFace embeddings for document similarity search
- Uses OpenRouter's GPT-4o for conversational responses

## Architecture

The agent follows this architecture:

1. **Document Ingestion**: PDF loaded via PyPDFLoader and split into chunks (1000 characters + 200 overlap)
2. **Vector Storage**: Chunks embedded and stored in ChromaDB using `sentence-transformers/all-MiniLM-L6-v2`
3. **Agent Loop**: LangGraph state machine that:
   - Receives user questions
   - Decides whether to retrieve information via tool call
   - Executes retrieval and feeds results back to LLM
   - Returns final answer

![Architecture Diagram](.claude/diagrams/rag_architecture.svg)

## Requirements

- Python 3.10+
- LangGraph, LangChain, ChromaDB
- HuggingFace transformers
- OpenRouter API key

## Setup

1. Create a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# or
.\.venv\Scripts\activate  # Windows
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Add your OpenRouter API key to `.env`:
```env
OPENROUTER_API_KEY=your_api_key_here
```

4. Place your PDF document in the root directory or update the `pdf_path` variable in `RAG_Agent.py`

## Usage

Run the agent:

```bash
python RAG_Agent.py
```

Then ask questions about the stock market performance data:

```
What is your question: What were the top performing sectors in 2024?
```

Type `exit` or `quit` to stop the agent.

## Project Structure

```
├── RAG_Agent.py          # Main agent implementation
├── requirements.txt      # Python dependencies
├── .env                 # Environment variables (API keys)
├── data/                # ChromaDB vector store persistence
├── Global Marketing Research  Gains  Gaps  and Guardrails.pdf  # Source document
└── README.md            # This file
```

## Key Components

### Agent State
```python
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages]
```

### Workflow Graph
- Entry point: `llm` node (decides whether to retrieve)
- Conditional: `should_continue` checks for tool calls
- `retriever_agent` node: executes retrieval tool
- Returns to `llm` with retrieved context

### Tools
- `retriever_tool`: Performs semantic search over embedded documents

## Technology Stack

| Component | Library |
|-----------|---------|
| Agent Framework | LangGraph 1.3.4 |
| LLM | GPT-4o via OpenRouter |
| Embeddings | sentence-transformers/all-MiniLM-L6-v2 |
| Vector DB | ChromaDB 1.5.9 |
| PDF Processing | PyPDF 7.4.1 |
| Text Splitting | RecursiveCharacterTextSplitter |

## Example Interactions

**User Query**: "What investment strategies showed the highest ROI in 2024?"

**Agent Response**: The agent retrieves relevant document chunks and synthesizes an answer citing specific sections from the PDF, including the source locations for verification.

## Notes

- The agent uses a 1000-token context window with 200 token overlap between chunks
- Returns top 5 most similar documents for each query
- System prompt enforces proper citation of sources in answers