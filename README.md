# Omni Agent Hub

A unified AI agent hub that integrates models from multiple vendors through a single web interface.

## Features

- **Multi-vendor Integration** — Connect models from OpenAI, Anthropic, Google, DeepSeek, and more via a unified API layer
- **Web Chat Interface** — Clean, responsive UI for interacting with any configured model
- **System Prompt Configuration** — Define and manage system prompts per session or globally
- **Custom Tools** — Register and configure custom tools available to models during inference
- **MCP Support** — Full Model Context Protocol support for extensible tool and resource integration
- **Tool Calling** — Structured tool/function calling with result injection across all supported models
- **Multi-turn Conversations** — Persistent conversation history with context management
- **Model Management** — Add, configure, and switch between models and providers from the UI

## Architecture

```
omni-agent-hub/
├── frontend/        # Web UI (React + TypeScript)
├── backend/         # API server (Node.js / Python)
├── providers/       # Vendor-specific model adapters
├── tools/           # Built-in and custom tool definitions
├── mcp/             # MCP server and client integration
└── config/          # Application configuration
```

## Getting Started

```bash
# Clone the repository
git clone https://github.com/carrot-codeing/omni-agent-hub.git
cd omni-agent-hub

# Install dependencies
npm install

# Configure your providers
cp config/providers.example.yaml config/providers.yaml
# Edit providers.yaml with your API keys

# Start the development server
npm run dev
```

## Supported Providers

| Provider   | Models                          |
|------------|---------------------------------|
| OpenAI     | GPT-4o, GPT-4.1, o3, o4-mini   |
| Anthropic  | Claude Opus 4, Sonnet 4, Haiku  |
| Google     | Gemini 2.5 Pro, Flash           |
| DeepSeek   | DeepSeek-V3, R1                 |
| Ollama     | Local models                    |

## License

MIT
