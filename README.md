# MCP + OpenAI Demo

A Streamlit-based MCP (Model Context Protocol) client that connects to an OpenAI-powered LLM with custom tools.

## Features

- **MCP Server** with 3 built-in tools:
  - `get_time(timezone)` - Get current time for any timezone
  - `calculate_operation(operation, a, b)` - Perform math operations
  - `check_system_status(system_name)` - Check system status

- **OpenAI Integration** - Uses GPT-4o-mini for tool selection and response generation

## Installation

```bash
pip install streamlit openai mcp python-dotenv
```

## Setup

1. Create a `.env` file with your OpenAI API key:
```bash
OPENAI_API_KEY=sk-your-key-here
```

2. Run the Streamlit app:
```bash
streamlit run app.py
```

## Architecture

```
User Input → OpenAI (decides tools) → MCP Server (executes tools) → OpenAI (final answer) → User
```

## Files

- `app.py` - Streamlit client with OpenAI integration
- `server.py` - MCP server with tool definitions
- `.env` - Environment variables (API keys)

## Requirements

- Python 3.10+
- anyio >= 4.0
- openai >= 2.0
- mcp >= 1.5.0
