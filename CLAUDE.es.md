# CLAUDE.es.md

Traducción al español de `CLAUDE.md`, únicamente como documentación de lectura. El archivo que Claude Code lee de verdad sigue siendo `CLAUDE.md` (en inglés); si cambias algo aquí, no afecta el comportamiento del agente.

## Qué es este repositorio

Material del curso de Anthropic "Building with the Claude API" / "Introduction to Agents". Contiene dos tipos de contenido distintos que no comparten código:

1. **Notebooks de Jupyter numerados en la raíz** (`1_MakingaRequest.ipynb` … `10_5_code_execution.ipynb`) — una lección cada uno, aproximadamente en orden del temario: peticiones crudas → prompts de sistema → streaming → salida estructurada → evaluaciones de prompts (`6_`, `001_*`) → ingeniería de prompts (`7_`) → uso de herramientas (`8_*`) → RAG (`9_*`: chunking, embeddings, base de datos vectorial, BM25, pipeline híbrido) → pensamiento extendido / imágenes / caché / ejecución de código (`10_*`). Cada notebook es autocontenido: repite `load_dotenv()` e instancia su propio cliente `Anthropic()`. Los artefactos de la raíz (`dataset.json`, `output.json`, `output.html`, `report.md`, `streaming.csv`, `earth.pdf`, `images/`) son entradas/salidas de esos notebooks, no datos de la aplicación.
2. **Un CLI de chat MCP** (`main.py` + `core/` + `mcp_client.py` + `mcp_server.py`), descrito en `README.md`.
3. **`app_starter/`** — un proyecto uv separado y empaquetado de forma independiente (con su propio `pyproject.toml`, `uv.lock` y tests) para un servidor MCP de herramientas de documentos. No mezcles sus imports con los del proyecto raíz.

## Comandos

Proyecto raíz (actualmente no existe un `pyproject.toml` en la raíz — solo `pyproject.toml.bak`; el entorno virtual en `.venv` y `uv.lock` ya están poblados):

```bash
python main.py                 # ejecuta el CLI de chat MCP
python main.py other_server.py # conecta además los servidores MCP extra pasados como argv
python mcp_server.py           # ejecuta el servidor MCP de documentos de forma independiente (stdio)
python mcp_client.py           # prueba rápida: conectar y listar herramientas
```

Define `USE_UV=1` en `.env` para que `main.py` lance el servidor de documentos con `uv run` en lugar de `python`.

`app_starter/`:

```bash
uv pip install -e .   # desde dentro de app_starter/
uv run main.py        # arranca el servidor MCP de herramientas de documentos
uv run pytest         # todos los tests
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_binary_document_to_markdown_with_pdf  # un solo test
```

No hay configuración de linting ni de comprobación de tipos. Los notebooks necesitan además `voyageai` (lecciones de RAG) y pandas/numpy/matplotlib/seaborn/sklearn (`10_5`), que no están declarados en ningún manifiesto.

## Entorno

`.env` (ignorado por git) proporciona `CLAUDE_MODEL`, `ANTHROPIC_API_KEY` y `USE_UV`. `main.py` verifica con asserts que las dos primeras no estén vacías en tiempo de importación. `core/claude.py` construye `Anthropic()` sin argumentos, así que toma `ANTHROPIC_API_KEY` del entorno después de `load_dotenv()`.

## Arquitectura del chat MCP

`main.py` construye todo dentro de un único `AsyncExitStack`, de modo que todos los subprocesos MCP se cierran juntos:

- **`MCPClient`** (`mcp_client.py`) — un subproceso stdio por servidor MCP, envolviendo una `mcp.ClientSession`. Se usa como gestor de contexto asíncrono (`connect()` / `cleanup()`). `read_resource()` convierte los recursos `application/json` en objetos de Python y devuelve el resto de recursos de texto como strings.
- **`Claude`** (`core/claude.py`) — envoltorio síncrono y ligero sobre `client.messages.create`; gestiona `max_tokens`, `thinking` opcional, `tools` y utilidades para añadir turnos de usuario/asistente y aplanar bloques de texto.
- **`Chat`** (`core/chat.py`) — el bucle del agente: llama a Claude con la unión de las herramientas de todos los clientes y, mientras `stop_reason == "tool_use"`, ejecuta las herramientas solicitadas y devuelve los resultados como un turno de usuario. Las subclases sobrescriben `_process_query` para dar forma al mensaje inicial.
- **`ToolManager`** (`core/tools.py`) — agrega las herramientas de todos los clientes en esquemas de herramientas de Anthropic y resuelve una llamada recorriendo los clientes hasta encontrar el primero que expone ese nombre. Por tanto los nombres de herramienta son efectivamente globales; una colisión de nombres entre servidores se resuelve silenciosamente hacia el cliente que aparezca primero.
- **`CliChat`** (`core/cli_chat.py`) — añade dos sintaxis de front-end sobre `Chat._process_query`:
  - Las menciones `@doc_id` se resuelven contra `docs://documents` en `doc_client` y se insertan como bloques `<document id=...>` en el prompt, de forma que el modelo normalmente no necesita una llamada a herramienta para leerlos.
  - `/comando arg` se mapea a un *prompt* MCP obtenido de `doc_client` y convertido en parámetros de mensaje, reemplazando por completo el prompt normal.
- **`CliApp`** (`core/cli.py`) — REPL de prompt-toolkit que ofrece autocompletado de `@`/`/` y sugerencias automáticas, alimentado por los recursos y prompts del servidor de documentos.

`doc_client` es privilegiado: los recursos, los prompts y el autocompletado de `@`/`/` provienen específicamente de él, mientras que las herramientas vienen de todos los clientes conectados.

`mcp_server.py` es el servidor de documentos de referencia — un diccionario `docs` en memoria expuesto como herramientas (`read_doc_contents`, `edit_document`), recursos (`docs://documents`, `docs://documents/{doc_id}`) y un prompt (`format`). Todavía conserva comentarios TODO del curso; algunos (por ejemplo, un prompt `summarize`) están realmente sin implementar aunque `README.md` documente `/summarize`. Añadir un documento significa editar ese diccionario.

## Notas sobre Windows

Este proyecto se desarrolla en Windows. `main.py` y `mcp_client.py` instalan `WindowsProactorEventLoopPolicy` antes de `asyncio.run` — es necesario para el transporte de subprocesos stdio. Mantén esa protección en cualquier nuevo punto de entrada asíncrono. El `main()` de `mcp_client.py` todavía tiene codificada una ruta absoluta al intérprete de una configuración de máquina anterior; es solo andamiaje de pruebas.

## Puntos ásperos conocidos

- `mcp_client.py` define `list_tools` y `call_tool` dos veces; ganan las definiciones posteriores. El primer `call_tool` devuelve `result.result` (incorrecto) — el que realmente se usa devuelve el propio `CallToolResult`.
- `ToolManager.execute_tool_requests` referencia `tool_output` en su rama `except` antes de que esté garantizado que tenga valor, así que una excepción en una herramienta puede lanzar `UnboundLocalError` en lugar de reportar el error.
