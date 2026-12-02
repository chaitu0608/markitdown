# MarkItDown in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [microsoft/markitdown](https://github.com/microsoft/markitdown) by Microsoft · License: MIT (see LICENSE).

**Layer:** Eyes — How agents read the world: documents, websites and files of unknown type.

## What it is

A Python tool and library that converts many file formats to Markdown that keeps headings, lists, tables and links — the format LLMs read best. Ships a CLI, a Python API, plugins (e.g. OCR) and an MCP server.

## Its job in a swarm

The reading eye. Every file a user drops into the swarm goes through MarkItDown first, so agents get compact, structured text instead of binary blobs.

## Install

```bash
pip install 'markitdown[all]'
```

## Quick start

```bash
markitdown report.pdf -o report.md

# or from Python
python - <<'PY'
from markitdown import MarkItDown
print(MarkItDown().convert("deck.pptx").text_content[:500])
PY
```

## Wiring it in, step by step

1. pip install 'markitdown[all]'.
2. Convert with the CLI or MarkItDown().convert().
3. Optionally run markitdown-mcp so agents can call it as a tool.
4. Feed the Markdown into LangExtract or your RAG index.

## Works well with

- **Magika** — AI file-type detection that knows what a file really is, even when the name lies. ([mirror](https://github.com/chaitu0608/magika))
- **LangExtract** — Turns messy text into structured data and links every field to its exact source span. ([mirror](https://github.com/chaitu0608/langextract))
- **Crawl4AI** — Open-source crawler that turns any website into LLM-ready Markdown. ([mirror](https://github.com/chaitu0608/crawl4ai))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `markitdown --version` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://github.com/microsoft/markitdown
