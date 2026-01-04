# Canvas MCP - Codebase Structure Map

## Project Overview
**Project**: canvas-mcp  
**Type**: Model Context Protocol (MCP) Server  
**Language**: Python  
**Version**: 1.0.5  
**Purpose**: AI-powered interface for Canvas Learning Management System

## Repository Statistics
- **Stars**: 39
- **Forks**: 16
- **License**: MIT
- **Python Version**: 3.10+

## Directory Structure

```
canvas-mcp/
├── src/canvas_mcp/
│   ├── __init__.py                # Package initialization
│   ├── server.py                  # Main server entry point
│   ├── core/                      # Core functionality
│   │   ├── config.py              # Configuration management
│   │   ├── logging.py             # Logging utilities
│   │   ├── client.py              # Canvas API client
│   │   └── auth.py                # Authentication handlers
│   ├── code_api/                  # Canvas Code API integration
│   ├── resources/                 # MCP resources and prompts
│   ├── tools/                     # Tool implementations
│   │   ├── __init__.py
│   │   ├── course_tools.py        # Course management tools
│   │   ├── assignment_tools.py    # Assignment tools
│   │   ├── discussion_tools.py    # Discussion forum tools
│   │   ├── student_tools.py       # Student-specific tools
│   │   ├── messaging_tools.py     # Messaging tools
│   │   ├── rubric_tools.py        # Rubric tools
│   │   ├── peer_review_tools.py   # Peer review tools
│   │   ├── accessibility_tools.py # Accessibility tools
│   │   ├── discovery_tools.py     # Discovery tools
│   │   └── code_execution_tools.py # Code execution
│   └── tools.py                   # Tool registration hub
├── tools/
│   ├── README.md                  # Tool documentation
│   └── TOOL_MANIFEST.json         # Tool registry
├── tests/                         # Test suite
├── examples/                      # Example usage
├── docs/                          # Documentation
├── pyproject.toml                 # Python project config
├── package.json                   # Node.js dependencies (for TypeScript tools)
├── tsconfig.json                  # TypeScript config
├── Dockerfile                     # Docker containerization
├── server.json                    # MCP server configuration
├── env.template                   # Environment variables template
├── start_canvas_server.sh         # Startup script
├── AGENTS.md                      # AI agent guide
├── README.md                      # Main documentation
├── SECURITY.md                    # Security documentation
└── LICENSE                        # MIT License
```

## Key Files & Purposes

| File | Purpose | Type |
|------|---------|------|
| `src/canvas_mcp/server.py` | FastMCP server bootstrap and tool registration | Entry Point |
| `src/canvas_mcp/core/client.py` | Canvas API HTTP client with auth | Core |
| `src/canvas_mcp/core/config.py` | Configuration and environment setup | Core |
| `src/canvas_mcp/tools/` | 40+ MCP tool implementations | Tools |
| `tools/TOOL_MANIFEST.json` | Tool registry and metadata | Metadata |
| `pyproject.toml` | Project dependencies and build config | Config |
| `tests/` | Unit and integration tests | Testing |

## Component Organization

**Core Layers:**
1. **MCP Server** - FastMCP framework wrapper
2. **Canvas Client** - HTTP API communication
3. **Tool Modules** - Categorized tool implementations
4. **Resources** - MCP resources and prompt templates

**Tool Categories (40+ tools):**
- Student Tools (5)
- Educator Tools (6)
- Shared Tools (5)
- Peer Review Tools (3)
- Discussion Tools (3)
- Rubric Tools (2)
- Messaging Tools (2)
- Accessibility Tools
- Discovery Tools
- Code Execution Tools

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Framework | FastMCP (Anthropic MCP) |
| Language | Python 3.10+ |
| HTTP Client | httpx, requests |
| Config | python-dotenv, Pydantic |
| Type Checking | mypy |
| Testing | pytest, pytest-asyncio |
| Linting | ruff, black |
| Container | Docker |

## Build & Distribution

- **Build System**: Hatchling
- **Package Entry**: `canvas-mcp-server` command
- **Distribution**: PyPI (Python package)
- **Container**: Docker image for deployment
- **CLI**: `start_canvas_server.sh` shell script

## Development Workflow

```
pyproject.toml → Dependencies
    ↓
src/canvas_mcp/ → Source code
    ↓
tests/ → Automated testing
    ↓
Docker → Container image
    ↓
PyPI → Distribution
```

## Scale & Complexity

- **Lines of Code**: ~5,000-10,000 (estimated)
- **Tool Count**: 40+
- **External APIs**: Canvas LMS REST API
- **Async Support**: Full asyncio support via FastMCP
- **Testing**: Comprehensive test suite
- **Documentation**: Multi-format (README, Markdown, GitHub Pages)

