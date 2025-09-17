# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a native Python implementation of the Model Context Protocol (MCP) without using the FastMCP framework. The project provides both client and server implementations with streaming support for real-time communication.

## Core Architecture

### Module Structure
- `protocol.py` - Core MCP protocol definitions (MCPRequest, MCPResponse, MCPNotification, Tool, Resource, Prompt dataclasses)
- `server.py` - MCPServer class with decorators for tools (@server.tool), resources (@server.resource), and prompts (@server.prompt)
- `client.py` - MCPClient class with support for both TCP and stdio transports
- Multiple demo/test files showing different use cases and integrations

### Key Design Patterns
- **Decorator-based registration**: Tools, resources, and prompts are registered using decorators on the server
- **Async/await throughout**: All network operations and tool execution use async patterns
- **Streaming support**: Server can yield streaming responses using async generators
- **Transport abstraction**: Both TCP and stdio transports supported for client-server communication

## Common Development Commands

### Environment Setup
```bash
# Install dependencies using Poetry
poetry install

# Activate virtual environment
poetry shell
```

### Running Servers
```bash
# Run basic demo server (TCP on port 3001)
python mcp/server.py

# Run Kimi AI integration server
python mcp/kimi_working_demo.py

# Run web-based chat server
python mcp/final_mcp_web_chat.py
```

### Running Clients and Tests
```bash
# Run basic client test
python mcp/client.py

# Run interactive demo
python mcp/demo_interactive.py

# Run streaming tests
python mcp/test_streaming.py

# Run specific server tests
python mcp/test_mcp_connection.py
```

## Configuration

### Environment Variables
Create a `.env` file from `.env.example` for Kimi AI integration:
- `KIMI_API_KEY` - Required for Kimi AI services
- `KIMI_BASE_URL` - API endpoint (defaults to https://api.moonshot.cn/v1)

## Development Patterns

### Creating a New Tool
```python
@server.tool("tool_name", "Description of what the tool does")
async def my_tool(param1: str, param2: int = 5):
    # Tool implementation
    return "result"

# For streaming tools, use async generator:
@server.tool("streaming_tool", "Streams data")
async def streaming_tool():
    for i in range(10):
        yield f"Chunk {i}"
        await asyncio.sleep(0.1)
```

### Creating a New Resource
```python
@server.resource("config://settings", "settings", "application/json")
def get_settings():
    return {"key": "value"}
```

### Creating a New Prompt
```python
@server.prompt("greeting", "Generate greeting messages")
def greeting_prompt(name: str = "User"):
    return {"role": "user", "content": f"Hello {name}"}
```

## Transport Options

The implementation supports two transport mechanisms:
- **TCP**: For networked communication (default port 3001)
- **stdio**: For process-based communication (used with external process spawning)

Choose the appropriate transport based on your deployment scenario.

## Testing Strategy

Tests are organized by functionality:
- `test_*.py` files for unit/integration testing
- `demo_*.py` files for interactive demonstrations
- Web-based tests using local HTTP servers for UI testing

The codebase emphasizes practical examples and working demonstrations over formal unit tests.