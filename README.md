# Claude Course — Building with the Claude API & Introduction to Agents

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Anthropic](https://img.shields.io/badge/Anthropic-Claude%20API-D97757?logo=anthropic&logoColor=white)](https://docs.anthropic.com/)
[![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-1E1E1E)](https://modelcontextprotocol.io/)
[![uv](https://img.shields.io/badge/uv-package%20manager-DE5FE9)](https://github.com/astral-sh/uv)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Hands-on coursework and reference implementations from Anthropic's official courses
[**Building with the Claude API**](https://anthropic.skilljar.com/) and **Introduction to Agents**.

The repository goes from a single raw HTTP request all the way to a working **agent loop** with tool use,
a **hybrid RAG pipeline** (semantic + keyword retrieval with reranking), and a **CLI chat client built on the
Model Context Protocol (MCP)**. Every notebook is self-contained and runnable; the CLI is a real application.

> 📜 Both course certificates are included in the repository root
> ([Claude API](BuldingwithAPIClaude_Certificate.pdf) · [Introduction to Agents](Anthropic_IntroductionAgent_certificate.pdf)).

---

## ✨ What's inside

| Area | What is demonstrated |
|---|---|
| **Claude API fundamentals** | Raw requests, multi-turn conversations, system prompts, temperature, token budgets |
| **Streaming** | Server-sent events, incremental rendering, streaming tool calls |
| **Structured output** | Forcing JSON/XML-shaped responses and parsing them safely |
| **Prompt evaluation** | Building a dataset, running an eval workflow, model-graded scoring, HTML reports |
| **Prompt engineering** | Systematic prompt improvement loop applied to a real task |
| **Tool use** | Custom tools, the tool-execution loop, the text editor tool, server-side web search |
| **RAG** | Chunking strategies, embeddings (Voyage AI), vector DB, BM25, hybrid retrieval + reranking |
| **Advanced features** | Extended thinking, image analysis, prompt caching, code execution |
| **Agents & MCP** | A production-shaped MCP client/server pair and an agentic CLI chat application |

---

## 🗂️ Repository structure

```
.
├── 1_MakingaRequest.ipynb … 10_5_code_execution.ipynb   # Lesson notebooks, in curriculum order
├── 001_prompt_evals*.ipynb                              # Prompt-evaluation workflow (dataset → grader → report)
│
├── main.py                    # Entry point of the MCP chat CLI
├── mcp_client.py              # MCPClient: one stdio subprocess per MCP server
├── mcp_server.py              # Reference document server (tools, resources, prompts)
├── core/
│   ├── claude.py              # Thin wrapper over client.messages.create
│   ├── chat.py                # The agent loop (call → tool_use → feed results back)
│   ├── cli_chat.py            # @document mentions and /command prompts
│   ├── cli.py                 # prompt-toolkit REPL with completion
│   └── tools.py               # Tool aggregation and dispatch across servers
│
└── app_starter/               # Independent uv project: document-tools MCP server + pytest suite
    ├── tools/document.py      # PDF/DOCX → Markdown conversion tools
    └── tests/
```

### Notebook map

| Prefix | Topic |
|---|---|
| `1_` – `3_` | Requests, system prompts, chatbot exercise, temperature |
| `4_` – `5_` | Streaming responses, structured data extraction |
| `6_`, `001_` | Prompt evaluation workflow, eval functions, model grader |
| `7_` | Prompt engineering |
| `8_*` | Tool use: custom tools, streaming tools, text editor tool, web search |
| `9_*` | RAG: chunking → embeddings → vector DB → BM25 → hybrid pipeline |
| `10_*` | Extended thinking, image analysis, prompt caching, code execution |

---

## 🏛️ MCP chat architecture

The CLI wires everything inside a single `AsyncExitStack`, so all MCP subprocesses shut down together.

```
                 ┌───────────────┐
   user input ──▶│    CliApp     │  prompt-toolkit REPL, @/ autocompletion
                 └───────┬───────┘
                         ▼
                 ┌───────────────┐   @doc_id  → inlined document contents
                 │    CliChat    │   /command → MCP prompt from the doc server
                 └───────┬───────┘
                         ▼
    ┌────────────────────────────────────────┐
    │   Chat  — agent loop                   │
    │   while stop_reason == "tool_use":     │◀── Claude (Anthropic API)
    │       execute tools, feed results back │
    └───────┬────────────────────────────────┘
            ▼
     ┌─────────────┐      ┌──────────────────────────────┐
     │ ToolManager │─────▶│ MCPClient(s) over stdio      │
     └─────────────┘      │ doc server + any extra server│
                          └──────────────────────────────┘
```

- **`MCPClient`** — wraps an `mcp.ClientSession` as an async context manager; parses `application/json` resources into Python objects.
- **`ToolManager`** — merges every connected server's tools into one Anthropic tool schema list and routes each call to the server that exposes it.
- **`doc_client`** is privileged: resources, prompts and `@`/`/` completion come from it, while tools come from *all* connected servers.

---

## 🚀 Getting started

### Prerequisites

- Python 3.10+
- An [Anthropic API key](https://console.anthropic.com/settings/keys)
- A [Voyage AI key](https://dash.voyageai.com) (only for the RAG notebooks)

### 1. Clone and configure

```bash
git clone https://github.com/MauricioTorrez1/Claude_Course.git
cd Claude_Course
cp .env.example .env   # then fill in your keys
```

`.env` is gitignored — no key ever reaches the repository.

### 2. Install dependencies

With [uv](https://github.com/astral-sh/uv) (recommended):

```bash
uv venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
uv pip install -e .              # CLI only
uv pip install -e ".[notebooks]" # CLI + lesson notebooks
```

With plain pip:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[notebooks]"
```

### 3. Run

```bash
python main.py                    # start the MCP chat CLI
python main.py other_server.py    # also connect extra MCP servers
python mcp_server.py              # run the document server standalone (stdio)
jupyter lab                       # open the lesson notebooks
```

The `app_starter/` document-tools server is packaged separately:

```bash
cd app_starter
uv pip install -e .
uv run main.py     # start the server
uv run pytest      # run the test suite
```

---

## 💬 Using the CLI

| Syntax | Effect |
|---|---|
| `Tell me about @deposition.md` | Inlines the document's contents into the prompt (no tool call needed) |
| `/format deposition.md` | Runs an MCP *prompt* exposed by the document server |
| `Tab` | Autocompletes document IDs and commands |

Documents live in the `docs` dictionary inside `mcp_server.py`.

---

## 🪟 Windows notes

This project is developed on Windows. `main.py` and `mcp_client.py` install
`WindowsProactorEventLoopPolicy` before `asyncio.run` — required for the MCP stdio subprocess transport.
Keep that guard on any new async entry point.

---

## 🧭 Roadmap

- [ ] Implement the `summarize` prompt in `mcp_server.py`
- [ ] Deduplicate the legacy `list_tools` / `call_tool` definitions in `mcp_client.py`
- [ ] Harden `ToolManager.execute_tool_requests` error handling
- [ ] Add lint (`ruff`) and type checking (`mypy`) to the root project

---

## 📄 License & attribution

Source code in this repository is released under the [MIT License](LICENSE).

Course material, exercise prompts and sample datasets originate from Anthropic's public courses at
[anthropic.skilljar.com](https://anthropic.skilljar.com/) and remain the property of their authors.
This repository is a personal learning portfolio and is not affiliated with or endorsed by Anthropic.

---

## 👤 Author

**Mauricio Torrez** — Telecommunications / Systems Engineering student, focused on backend and AI engineering.

[![GitHub](https://img.shields.io/badge/GitHub-MauricioTorrez1-181717?logo=github&logoColor=white)](https://github.com/MauricioTorrez1)
