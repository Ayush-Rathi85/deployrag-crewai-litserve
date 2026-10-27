# DeployRAG — Production Agentic RAG Server & Client

A clean, production-ready client/server architecture (`server.py` + `client.py`) for serving multi-agent **CrewAI** workflows over high-performance **LitServe** REST endpoints—supporting both cloud LLMs and local **Ollama** (`qwen3`) inference.

---

## Key Capabilities

- **Multi-Agent CrewAI Pipeline:** Coordinates a `Researcher` agent (equipped with `SerperDevTool` web search) and a `Writer` agent to research queries and synthesize concise reports.
- **High-Throughput LitServe API:** Wraps the CrewAI pipeline in `ls.LitAPI` (`AgenticRAGAPI`) for scalable, batched HTTP serving.
- **Cloud or Local LLM Support:** Works with OpenAI API keys out of the box or locally via Ollama (`LLM(model="ollama/qwen3")`).
- **Simple Python Client:** Includes `client.py` for sending queries to the `/predict` endpoint and testing end-to-end responses.

---

## How It Works

```
Client Request (client.py) ──▶ LitServe /predict (server.py)
                                      │
                                      ▼
                     CrewAI Crew: Researcher (SerperDevTool) ──▶ Writer ──▶ Synthesized Report
```

1. **Setup (`server.py`):** Initializes the `Researcher` and `Writer` agents, binds their sequential `Task` definitions into a `Crew`, and exposes the service via `LitServer`.
2. **Execution:** Incoming queries trigger web-augmented research followed by structured report synthesis.
3. **Client Invocation (`client.py`):** Sends JSON payloads to the running LitServe endpoint and prints the agentic response.

---

## Project Structure

```text
08_deploy_agentic_rag/
├── server.py              # LitServe + CrewAI multi-agent server
├── client.py              # Example HTTP client for querying the server
├── .env.example           # API key template (SERPER_API_KEY, OPENAI_API_KEY)
└── README.md              # Project documentation
```

---

## Quickstart

### 1. Configure Environment

Copy `.env.example` to `.env` and add your keys (or uncomment the Ollama `qwen3` configuration in `server.py` for local inference):

```env
SERPER_API_KEY=your_serper_api_key
OPENAI_API_KEY=your_openai_api_key
```

### 2. Install & Run

```bash
pip install crewai crewai-tools litserve requests python-dotenv

# Terminal 1: Start the server
python server.py

# Terminal 2: Run the client
python client.py
```

---

## Tech Stack

- **Agents & Tools:** CrewAI, CrewAI Tools (`SerperDevTool`), Ollama (`qwen3` optional)
- **Serving:** LitServe, Python, Requests

---

## Author

- **Ayush Rathi** (M.Sc. Data Science, Manipal Academy of Higher Education)
- **GitHub:** [@Ayush-Rathi85](https://github.com/Ayush-Rathi85) · **LinkedIn:** [ayush-rathi04](https://www.linkedin.com/in/ayush-rathi04) · **Kaggle:** [ayushrathi47](https://www.kaggle.com/ayushrathi47)
