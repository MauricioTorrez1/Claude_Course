# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Coursework for Anthropic's "Building with the Claude API" / "Introduction to Agents" courses. It contains two distinct kinds of content that do not share code:

1. **Numbered Jupyter notebooks at the root** (`1_MakingaRequest.ipynb` … `10_5_code_execution.ipynb`) — one lesson each, roughly in curriculum order: raw requests → system prompts → streaming → structured output → prompt evals (`6_`, `001_*`) → prompt engineering (`7_`) → tool use (`8_*`) → RAG (`9_*`: chunking, embeddings, vector DB, BM25, hybrid pipeline) → extended thinking / images / caching / code execution (`10_*`). Each notebook is self-contained: it re-does `load_dotenv()` and instantiates its own `Anthropic()` client. Artifacts at the root (`dataset.json`, `output.json`, `output.html`, `report.md`, `streaming.csv`, `earth.pdf`, `images/`) are inputs/outputs of those notebooks, not application data.
2. **An MCP chat CLI** (`main.py` + `core/` + `mcp_client.py` + `mcp_server.py`), described in `README.md`.
3. **`app_starter/`** — a separate, independently packaged uv project (its own `pyproject.toml`, `uv.lock`, tests) for a document-tools MCP server. Do not mix its imports with the root project.

## Commands

Root project (no root `pyproject.toml` currently exists — only `pyproject.toml.bak`; the venv in `.venv` and `uv.lock` are already populated):

```bash
python main.py                 # run the MCP chat CLI
python main.py other_server.py # additionally connect extra MCP servers passed as argv
python mcp_server.py           # run the document MCP server standalone (stdio)
python mcp_client.py           # smoke-test: connect and list tools
```

Set `USE_UV=1` in `.env` to make `main.py` spawn the doc server via `uv run` instead of `python`.

`app_starter/`:

```bash
uv pip install -e .   # from inside app_starter/
uv run main.py        # start the document-tools MCP server
uv run pytest         # all tests
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_binary_document_to_markdown_with_pdf  # single test
```

There is no lint or type-check setup. Notebooks additionally need `voyageai` (RAG lessons) and pandas/numpy/matplotlib/seaborn/sklearn (`10_5`), which are not declared in any manifest.

## Environment

`.env` (gitignored) supplies `CLAUDE_MODEL`, `ANTHROPIC_API_KEY`, and `USE_UV`. `main.py` asserts the first two are non-empty at import time. `core/claude.py` constructs `Anthropic()` with no arguments, so it picks up `ANTHROPIC_API_KEY` from the environment after `load_dotenv()`.

## MCP chat architecture

`main.py` builds everything inside a single `AsyncExitStack`, so all MCP subprocesses shut down together:

- **`MCPClient`** (`mcp_client.py`) — one stdio subprocess per MCP server, wrapping an `mcp.ClientSession`. Used as an async context manager (`connect()` / `cleanup()`). `read_resource()` parses `application/json` resources into Python objects and returns other text resources as strings.
- **`Claude`** (`core/claude.py`) — thin synchronous wrapper over `client.messages.create`; owns `max_tokens`, optional `thinking`, `tools`, and helpers to append user/assistant turns and flatten text blocks.
- **`Chat`** (`core/chat.py`) — the agent loop: call Claude with the union of all clients' tools, and while `stop_reason == "tool_use"`, execute the requested tools and feed results back as a user turn. Subclasses override `_process_query` to shape the initial message.
- **`ToolManager`** (`core/tools.py`) — aggregates tools across all clients into Anthropic tool schemas, and resolves a tool call by scanning clients for the first one exposing that name. Tool names are therefore effectively global; a name collision across servers silently resolves to whichever client is listed first.
- **`CliChat`** (`core/cli_chat.py`) — adds two front-end syntaxes on top of `Chat._process_query`:
  - `@doc_id` mentions are resolved against `docs://documents` on `doc_client` and inlined as `<document id=...>` blocks in the prompt, so the model usually does not need a tool call to read them.
  - `/command arg` maps to an MCP *prompt* fetched from `doc_client` and converted into message params, replacing the normal prompt entirely.
- **`CliApp`** (`core/cli.py`) — prompt-toolkit REPL providing `@`/`/` completion and auto-suggestion, populated from the doc server's resources and prompts.

`doc_client` is privileged: resources, prompts, and `@`/`/` completion all come from it specifically, while tools come from every connected client.

`mcp_server.py` is the reference document server — an in-memory `docs` dict exposed as tools (`read_doc_contents`, `edit_document`), resources (`docs://documents`, `docs://documents/{doc_id}`), and a prompt (`format`). It still carries course TODO comments; some (e.g. a `summarize` prompt) are genuinely unimplemented even though `README.md` documents `/summarize`. Adding a document means editing that dict.

## Windows notes

This project is developed on Windows. `main.py` and `mcp_client.py` install `WindowsProactorEventLoopPolicy` before `asyncio.run` — required for stdio subprocess transport. Keep that guard on any new async entry point. `mcp_client.py`'s `main()` still hardcodes an absolute interpreter path from an older machine layout; it is test scaffolding only.

## Known rough edges

- `mcp_client.py` defines `list_tools` and `call_tool` twice; the later definitions win. The first `call_tool` returns `result.result` (wrong) — the effective one returns the `CallToolResult` itself.
- `ToolManager.execute_tool_requests` references `tool_output` in its `except` branch before it is guaranteed to be bound, so a tool exception can raise `UnboundLocalError` instead of reporting the error.
