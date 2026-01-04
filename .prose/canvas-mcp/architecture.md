# Canvas MCP - Architecture Documentation

## System Architecture Overview

```
┌────────────────────────────────────────────────────────────────┐
│                    MCP Clients Layer                            │
│  (Claude Desktop, Cursor, Zed, Windsurf, Continue, etc)       │
└───────────────────────┬────────────────────────────────────────┘
                        │ MCP Protocol (JSON-RPC over stdio)
        ┌───────────────▼───────────────────┐
        │   Model Context Protocol (MCP)    │
        │  ┌─────────────────────────────┐  │
        │  │  Request/Response Handler   │  │
        │  └──────────────┬──────────────┘  │
        └─────────────────┼──────────────────┘
                         │
┌────────────────────────▼──────────────────────────────────────┐
│                  FastMCP Server Core                          │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  Tool Registry & Dispatcher                            │ │
│  │  - Route MCP requests to correct tool handler          │ │
│  │  - Parse tool arguments                                │ │
│  │  - Validate inputs                                     │ │
│  └──────────────┬───────────────────────────────────────────┘ │
│                 │                                              │
│  ┌──────────────▼───────────────────────────────────────────┐ │
│  │  Tool Modules (40+ Tools)                              │ │
│  │  ├─ Student Tools (5)       - get_my_upcoming_*        │ │
│  │  ├─ Educator Tools (6)      - list_*, bulk_grade_*     │ │
│  │  ├─ Course Tools (5)        - get_course_details, etc  │ │
│  │  ├─ Discussion Tools (3)    - list_*, post_*           │ │
│  │  ├─ Rubric Tools (2)        - get_*, create_*          │ │
│  │  ├─ Peer Review Tools (3)   - list_*, complete_*       │ │
│  │  ├─ Messaging Tools (2)     - send_conversation        │ │
│  │  ├─ Accessibility Tools     - auto-format, etc         │ │
│  │  ├─ Discovery Tools         - search_canvas_tools      │ │
│  │  └─ Code Execution (1)      - execute_typescript       │ │
│  └──────────────┬───────────────────────────────────────────┘ │
│                 │                                              │
│  ┌──────────────▼───────────────────────────────────────────┐ │
│  │  Canvas Client Layer (core/client.py)                  │ │
│  │  ┌──────────────────────────────────────────────────┐  │ │
│  │  │  HTTP Request Builder                           │  │ │
│  │  │  - Add Authorization header (Bearer token)      │  │ │
│  │  │  - Format URLs                                  │  │ │
│  │  │  - Handle request/response serialization        │  │ │
│  │  └──────────────┬────────────────────────────────────┘  │ │
│  │                 │                                        │ │
│  │  ┌──────────────▼────────────────────────────────────┐  │ │
│  │  │  Async HTTP Client (httpx)                       │  │ │
│  │  │  - Parallel requests (max_concurrent=5)          │  │ │
│  │  │  - Automatic retries                             │  │ │
│  │  │  - Connection pooling                            │  │ │
│  │  └────────────────────────────────────────────────────┘  │ │
│  └──────────────┬───────────────────────────────────────────┘ │
│                 │                                              │
│  ┌──────────────▼───────────────────────────────────────────┐ │
│  │  Support Services                                      │ │
│  │  ├─ core/config.py - Configuration management         │ │
│  │  ├─ core/logging.py - Structured logging              │ │
│  │  ├─ resources/ - MCP resources and prompts            │ │
│  │  └─ code_api/ - Code API integration                  │ │
│  └──────────────────────────────────────────────────────────┘ │
└────────────────────────┬──────────────────────────────────────┘
                         │ HTTPS + Bearer Token Auth
        ┌────────────────▼────────────────────┐
        │   Canvas LMS REST API               │
        │   https://canvas.example.com/api/v1 │
        │                                     │
        │  ├─ /users/                        │
        │  ├─ /courses/                      │
        │  ├─ /assignments/                  │
        │  ├─ /submissions/                  │
        │  ├─ /discussion_topics/            │
        │  ├─ /rubrics/                      │
        │  └─ ... (100+ endpoints)           │
        └─────────────────────────────────────┘
```

## Component Responsibilities

### 1. **MCP Protocol Handler** (FastMCP)
- **Responsibility**: Receive and route MCP JSON-RPC requests
- **Input**: JSON-RPC method calls from clients
- **Output**: JSON-RPC responses
- **Key Methods**:
  - `tools/call` - Execute a tool
  - `resources/list` - List available resources
  - `prompts/list` - List available prompts

### 2. **Tool Dispatcher**
- **Responsibility**: Map tool names to handler functions
- **Registration Pattern**: Each tool module registers its tools
- **Lifecycle**: Loaded once at startup, cached in memory

### 3. **Canvas API Client** (core/client.py)
- **Responsibility**: Handle all Canvas API communication
- **Features**:
  - Bearer token authentication
  - Automatic retry logic
  - Request/response logging
  - Error mapping and translation

### 4. **Configuration Layer** (core/config.py)
- **Responsibility**: Load and validate settings
- **Sources**: Configuration file, system settings, defaults
- **Validation**: Pydantic models ensure type safety

### 5. **Logging Layer** (core/logging.py)
- **Responsibility**: Structured logging for debugging
- **Levels**: DEBUG, INFO, WARNING, ERROR
- **Output**: Console and optionally file-based

## Data Flow Architecture

### Request Path
```
MCP Request (JSON-RPC)
    ↓
FastMCP Handler
    ↓
Tool Dispatcher
    ↓
Tool Function (e.g., get_my_upcoming_assignments)
    ↓
Canvas Client (core/client.py)
    ↓
HTTPS Request to Canvas API
    ↓
Canvas LMS
    ↓
Response JSON
    ↓
Canvas Client (parse response)
    ↓
Tool Function (process data)
    ↓
MCP Response (JSON-RPC)
    ↓
Client Application (Claude Desktop, etc)
```

## Module Dependencies

```
server.py (entry point)
    │
    ├─ FastMCP (external)
    │
    ├─ core/
    │   ├─ config.py
    │   │   └─ pydantic (external)
    │   ├─ logging.py
    │   └─ client.py
    │       └─ httpx (external)
    │
    ├─ tools/
    │   ├─ course_tools.py
    │   ├─ assignment_tools.py
    │   ├─ student_tools.py
    │   ├─ ... (more tools)
    │   └─ all depend on: core/client.py
    │
    ├─ resources/
    │   └─ register_resources_and_prompts()
    │
    └─ code_api/
        └─ TypeScript execution environment
```

## Scalability Architecture

### Horizontal Scaling
```
Multiple MCP Server Instances
    ↓
Load Balancer
    ↓
Canvas API (single, global)
```

- Each server instance runs independently
- Servers can be scaled independently
- Canvas API is the single point - cannot be horizontally scaled

### Vertical Scaling (within single server)
```
Concurrency Settings:
    ├─ max_concurrent = 5
    │  └─ Max 5 parallel Canvas API requests
    │
    ├─ request_timeout = 30s
    │  └─ Timeout for individual Canvas API calls
    │
    └─ rate_limit = ~700 req/10min
       └─ Canvas API rate limit
```

## Resilience Patterns

### 1. **Retry Logic**
```
Request fails
    ↓
Check error type
    ├─ Transient error (timeout, 5xx)
    │  └─ Retry with exponential backoff
    │
    └─ Permanent error (401, 404)
       └─ Fail immediately
```

### 2. **Circuit Breaker**
```
If Canvas API is down:
    ├─ First request: fail
    ├─ Next N requests: fail fast (no API call)
    └─ After timeout: try one request to check health
```

### 3. **Graceful Degradation**
```
Feature unavailable
    └─ Return partial results + error explanation
       Example: Some assignments missing → still show others
```

## Security Architecture

### 1. **Authentication Flow**
```
Client makes request
    ↓
Tool receives request
    ↓
Canvas Client adds Authorization header
    │ Header: "Authorization: Bearer {token}"
    ├─ Token loaded at startup
    ├─ Token validated on initialization
    └─ Token rotated via system reload
    ↓
Canvas API validates token
    ├─ If valid: process request
    └─ If invalid: return 401 Unauthorized
```

### 2. **Authorization Model**
- **Canvas API handles**: Who can access what data
- **MCP Server enforces**: API token valid, endpoint exists
- **Tool enforces**: Input validation

### 3. **Data Security**
- **In transit**: HTTPS only
- **At rest**: None (MCP is stateless)
- **Logging**: Tokens never logged, only endpoints and outcomes

## Extension Points

### Adding a New Tool
```
1. Create src/canvas_mcp/tools/new_tool.py
   └─ Implement function with @mcp.tool decorator
   
2. In tools/__init__.py:
   └─ Add register_new_tools() function
   
3. In server.py:
   └─ Call register_new_tools(mcp) in register_all_tools()
```

### Adding a New Resource/Prompt
```
1. Create resources/new_resource.py
   └─ Implement resource/prompt definitions
   
2. In resources/__init__.py:
   └─ Register new definitions
   
3. In server.py:
   └─ Call from register_resources_and_prompts()
```

## Performance Considerations

### Latency Budget (per request)
```
FastMCP overhead:         10ms
Tool logic:               20ms
Canvas API call:          100-500ms
JSON serialization:       10ms
─────────────────────────────────
Total per request:        150-550ms
```

### Memory Usage
```
Python runtime:           30-50MB
FastMCP framework:        10-20MB
Cached tools (40+):       20-50MB
Client connections:       5-10MB per active client
─────────────────────────
Typical usage:            75-150MB
```

### Network Usage
```
Per request:
    Request:   0.5-2KB
    Response:  1-10KB
    
Rate limit: ~700 req / 10 min
    = 70 req / min
    = 1.2 req / sec

Typical usage: 0.1-0.5 req/sec (well under limit)
```

