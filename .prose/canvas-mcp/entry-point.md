# Canvas MCP - Entry Point Analysis

## Main Entry Point: `server.py`

**File**: `src/canvas_mcp/server.py`  
**Type**: FastMCP Server Bootstrap  
**Entry Function**: `main()`  
**Package Script**: `canvas-mcp-server`

## Initialization Sequence

```
1. System Start
   └─ canvas-mcp-server command (from pyproject.toml scripts)
   
2. Module Import
   └─ src/canvas_mcp/server.py
      ├─ Import FastMCP framework
      ├─ Import core modules (config, logging, client)
      ├─ Import tool registration modules
      └─ Import resource registration modules
   
3. Configuration Loading
   └─ get_config() [core/config.py]
      ├─ Load environment variables (CANVAS_API_URL, CANVAS_API_TOKEN)
      ├─ Validate Canvas credentials
      ├─ Parse configuration via Pydantic
      └─ Return validated Config object
   
4. Server Creation
   └─ create_server()
      └─ FastMCP(config.mcp_server_name)
         └─ Initialize MCP server with name
   
5. Tool Registration
   └─ register_all_tools(mcp)
      ├─ register_course_tools()
      ├─ register_assignment_tools()
      ├─ register_discussion_tools()
      ├─ register_student_tools()
      ├─ register_messaging_tools()
      ├─ register_rubric_tools()
      ├─ register_peer_review_tools()
      ├─ register_peer_review_comment_tools()
      ├─ register_accessibility_tools()
      ├─ register_discovery_tools()
      ├─ register_code_execution_tools()
      └─ register_resources_and_prompts()
   
6. Optional: Connection Test
   └─ test_connection()
      └─ Make Canvas API call to /users/self
      
7. Server Runtime
   └─ mcp.run()
      ├─ Start HTTP server (FastMCP)
      └─ Listen for MCP requests
```

## Key Configuration Points

### Environment Variables (Configuration)
```
CANVAS_API_URL          # Canvas instance URL
CANVAS_API_TOKEN        # Canvas API token
CANVAS_DEBUG            # Debug logging enable/disable
MCP_SERVER_NAME         # Server name (default: canvas-mcp)
```

### Pydantic Config Model (core/config.py)
```python
class CanvasConfig:
    api_url: str          # Canvas API endpoint
    api_token: str        # Authentication token
    mcp_server_name: str  # MCP server identifier
    debug: bool          # Logging level
    timeout: int         # HTTP request timeout
```

## Server Architecture

### FastMCP Framework Stack

```
┌─────────────────────────────────────────┐
│      MCP Client (Claude/Cursor/etc)     │
└──────────────┬──────────────────────────┘
               │ MCP Protocol (JSON-RPC)
┌──────────────▼──────────────────────────┐
│   FastMCP Server (canvas-mcp-server)    │
│  ┌────────────────────────────────────┐ │
│  │  Tool Handlers (40+ tools)         │ │
│  ├────────────────────────────────────┤ │
│  │  Request Router & Dispatcher       │ │
│  ├────────────────────────────────────┤ │
│  │  Canvas API Client (core/client)   │ │
│  └────────────────────────────────────┘ │
└──────────────┬──────────────────────────┘
               │ HTTP + Bearer Token Auth
┌──────────────▼──────────────────────────┐
│      Canvas LMS REST API                │
│  (/users/self, /courses, etc)          │
└─────────────────────────────────────────┘
```

## Tool Registration Pattern

Each tool category follows a registration pattern:

```python
# In src/canvas_mcp/tools/__init__.py
from .course_tools import register_course_tools
from .assignment_tools import register_assignment_tools
# ... more imports

# In server.py
def register_all_tools(mcp: FastMCP) -> None:
    """Register all MCP tools."""
    register_course_tools(mcp)      # ~5 tools
    register_assignment_tools(mcp)  # ~6 tools
    # ... register other categories
    register_resources_and_prompts(mcp)
```

## Connection Testing

The server can optionally test Canvas API connectivity:

```
test_connection()
  ├─ Import canvas client
  ├─ Make async request to /users/self
  ├─ If success: Log "API connected"
  └─ If error: Log error message and return False
```

This validates:
- Canvas API URL is reachable
- API token is valid
- Network connectivity is working

## Runtime Flow

### Startup Steps

1. **Import & Parse** (100ms)
   - Load server.py
   - Import all modules
   - Parse command-line args

2. **Configure** (50ms)
   - Load environment variables
   - Validate settings
   - Setup logging

3. **Initialize Server** (50ms)
   - Create FastMCP instance
   - Setup request handlers

4. **Register Tools** (200ms)
   - Load all 40+ tools
   - Setup Canvas client
   - Register resources

5. **Test Connection** (500ms, optional)
   - Call Canvas API
   - Verify authentication

6. **Start Server** (ongoing)
   - Listen for MCP requests
   - Dispatch to tool handlers
   - Return results to client

**Total Startup Time**: ~1-2 seconds (with optional connection test)

## Error Handling at Startup

```
Configuration Error
  └─ Missing CANVAS_API_TOKEN → Exit with error message

Connection Error
  └─ Invalid Canvas API URL → Log warning, continue

Import Error
  └─ Missing dependency → Exit with helpful message
```

## MCP Server Lifecycle

```
create_server()         → FastMCP instance
        ↓
register_all_tools()    → Add 40+ tools
        ↓
validate_config()       → Check environment
        ↓
mcp.run()              → Start server
        ↓
Accept connections     → Listen for requests
        ↓
Dispatch requests      → Route to tools
        ↓
Return results         → Via MCP protocol
```

