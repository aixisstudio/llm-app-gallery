**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

# LLM App Gallery

Open-source applications you can actually run, grouped by what they do, with maturity notes. Activity changes - **check each repo's recent commits and issues before depending on it**.

How to read maturity: **Established** (large user base, regular releases), **Active** (maintained, younger), **Watch** (verify status first).

## Chat interfaces for local and hosted models

| App | What it is | Stack notes | Maturity |
|-----|-----------|-------------|----------|
| Open WebUI | self-hosted chat UI for Ollama and OpenAI-compatible APIs, RAG, users | Python/Svelte, Docker | Established |
| LibreChat | multi-provider chat with agents and plugins | Node, MongoDB | Established |
| LobeChat | polished chat UI with plugins and TTS | Next.js | Established |
| Jan | desktop app that runs models offline | desktop, llama.cpp | Active |
| GPT4All | desktop local chat, document chat | desktop | Established |
| Chatbox | simple cross-platform client for many APIs | Electron | Active |

## Chat with your documents

| App | What it is | Maturity |
|-----|-----------|----------|
| AnythingLLM | all-in-one document chat, workspaces, agents | Established |
| PrivateGPT | private document QA, local-first | Established |
| RAGFlow | deep document understanding RAG engine | Active |
| Khoj | personal AI assistant over your notes | Active |

## Workflow and agent builders

| App | What it is | Maturity |
|-----|-----------|----------|
| Dify | visual LLM app builder with RAG and agents | Established |
| Langflow | visual builder for agent and RAG flows | Established |
| Flowise | drag-and-drop LLM flows | **Watch**: the original repo is archived after an acquisition, verify the maintained path |
| n8n | workflow automation with AI nodes (source-available license) | Established |

## Coding assistants

| App | What it is | Maturity |
|-----|-----------|----------|
| Continue | open-source assistant for VS Code and JetBrains | Established |
| Aider | terminal pair programmer that edits your repo with git commits | Established |
| Cline | autonomous coding agent in the editor | Active |
| OpenHands | open agent platform for software tasks | Active |
| [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) | Shared MCP chatrooms and `@mention` coordination across 15 coding-agent harnesses with an Electron + SQLite local mini-server (`127.0.0.1:8787`, Node.js 22.5+), TS/Python SDKs, and optional hosted gateway. | Active (Apache-2.0 / MIT, pushed 2027-01-01) |

## Search and research

| App | What it is | Maturity |
|-----|-----------|----------|
| Perplexica | self-hosted AI search engine | Active |
| GPT Researcher | autonomous research reports from the web | Active |
| [Orkas](https://github.com/Orkas-AI/Orkas) | Local-first Electron app that coordinates specialist agents to turn research into reports and editable slides. | Active (2026-11-26 release) |

## Runtimes and servers

| App | What it is |
|-----|-----------|
| Ollama | easiest local model runtime and API |
| llama.cpp | the engine many apps build on |
| vLLM | high-throughput GPU serving |
| LocalAI | OpenAI-compatible local API for many model types |

## Before you run anything

1. **Read what it connects to.** Many apps add telemetry, update checks or cloud fallbacks by default.
2. **Run it in Docker or a separate user** if it executes code or touches your files.
3. **Watch its network behavior** with [Wiretap](https://github.com/aixisstudio/Wiretap) the first time you launch a new app: which hosts, how often, how much data.
4. **Pin versions.** Fast-moving projects break compatibility between releases.
5. **Check the license** if you plan commercial use (see [open-source-ai-models](https://github.com/aixisstudio/open-source-ai-models)).

## Contributing

Add an app with: what it does in one sentence, stack, and an honest maturity note (last release date helps). No pure marketing wording.

## Related from aiXis Studio

[llm-api-examples](https://github.com/aixisstudio/llm-api-examples) | [awesome-ai-agents](https://github.com/aixisstudio/awesome-ai-agents) | [ai-automation-tools](https://github.com/aixisstudio/ai-automation-tools) | [llm-app-gallery](https://github.com/aixisstudio/llm-app-gallery) | [awesome-local-llm](https://github.com/aixisstudio/awesome-local-llm) | **[Wiretap](https://github.com/aixisstudio/Wiretap)** - see what your apps send to these APIs.
