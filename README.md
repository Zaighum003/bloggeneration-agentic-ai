# Blog Generation Agentic AI App

A FastAPI + LangGraph project that generates SEO-friendly blog content using Groq LLMs.

The app supports:
- Blog generation from a topic
- Optional translation routing (currently Urdu and French)
- LangGraph Studio integration via `langgraph.json`

## Tech Stack

- Python
- FastAPI
- LangGraph
- LangChain
- Groq (`llama-3.1-8b-instant`)

## Project Structure

```text
.
|- app.py
|- main.py
|- langgraph.json
|- requirements.txt
|- _copy.env
|- src/
|  |- graphs/
|  |  |- graph_builder.py
|  |- llms/
|  |  |- groqllm.py
|  |- nodes/
|  |  |- blog_node.py
|  |- states/
|     |- blogstate.py
```

## How It Works

### 1. API Entry Point
`POST /blogs` in `app.py` accepts:
- `topic` (required for useful output)
- `language` (optional)

Flow:
- If only `topic` is provided, it runs the topic graph:
	1. Create title
	2. Generate content
- If `topic` and `language` are provided, it runs the language graph:
	1. Create title
	2. Generate content
	3. Route by language
	4. Translate for supported routes (`urdu`, `french`)

### 2. Graph Builder
`src/graphs/graph_builder.py` defines two graph setups:
- `build_topic_graph()`
- `build_language_graph()` with conditional edges from `route`

### 3. Blog Nodes
`src/nodes/blog_node.py` implements:
- `title_creation`
- `content_generation`
- `translation`
- `route`
- `route_decision`

### 4. LLM Provider
`src/llms/groqllm.py` initializes `ChatGroq` with model:
- `llama-3.1-8b-instant`

## Prerequisites

- Python 3.13+ (from `pyproject.toml`)
- Groq API key
- LangSmith key (optional for tracing, but expected by current code)

## Environment Variables

Create `.env` in the project root.

You can copy from `_copy.env`:

```env
LANGCHAIN_PROJECT=""
LANGCHAIN_API_KEY=""
GROQ_API_KEY=""
```

Notes:
- `LANGCHAIN_API_KEY` is copied into `LANGSMITH_API_KEY` in `app.py`.
- `GROQ_API_KEY` is required for model calls.

## Installation

### Option A: pip + requirements.txt

```bash
pip install -r requirements.txt
pip install python-dotenv
```

### Option B: uv (if you use `pyproject.toml`)

```bash
uv sync
uv add python-dotenv
```

## Run the API

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

API will be available at:
- `http://127.0.0.1:8000`
- Swagger docs: `http://127.0.0.1:8000/docs`

## API Usage

### Generate blog from topic

```bash
curl -X POST "http://127.0.0.1:8000/blogs" \
	-H "Content-Type: application/json" \
	-d '{"topic": "Agentic AI"}'
```

### Generate + translate blog

```bash
curl -X POST "http://127.0.0.1:8000/blogs" \
	-H "Content-Type: application/json" \
	-d '{"topic": "Agentic AI", "language": "french"}'
```

Supported language routes:
- `french`
- `urdu`

Important:
- For language routing, send lowercase values (or rely on `app.py` lowercasing input).
- Languages outside the defined routes are not handled by translation nodes.

## LangGraph Studio / CLI

`langgraph.json` is configured with:
- Graph id: `blog_generator_agent`
- Graph entry: `./src/graphs/graph_builder.py:graph`

This lets you run or inspect the graph using LangGraph tooling in your environment.

## Sample Requests File

`request.json` contains example payloads for:
- Topic-only generation
- Topic + French translation

## Known Limitations

- Translation routing is currently implemented only for Urdu and French.
- There are debug `print(...)` statements in runtime paths.
- Error handling can be improved in LLM setup and API input validation.

## Future Improvements

- Add robust input validation with Pydantic request models.
- Add unit/integration tests for graph nodes and API endpoint.
- Add fallback/default behavior for unsupported languages.
- Improve exception messages and logging.

