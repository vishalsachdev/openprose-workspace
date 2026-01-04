# Canvas MCP - Flow Trace: Tool Execution

## Typical User Request: "Show my upcoming assignments"

### Complete Execution Flow

```
User: "Show my upcoming assignments" 
  (via Claude Desktop / MCP Client)
│
├─ Step 1: MCP Request Routing
│  └─ FastMCP receives JSON-RPC request
│     ├─ Method: tools/call
│     ├─ Tool: get_my_upcoming_assignments
│     └─ Args: {days_ahead: 7}
│
├─ Step 2: Tool Dispatch
│  └─ FastMCP router matches tool name
│     └─ Finds registered tool handler
│
├─ Step 3: Tool Execution (student_tools.py)
│  └─ get_my_upcoming_assignments()
│     ├─ Get current user ID via /users/self
│     ├─ Get user's courses
│     ├─ For each course:
│     │  ├─ Call /courses/{id}/assignments
│     │  └─ Filter by due_date within N days
│     ├─ Sort assignments by due date
│     └─ Format results as structured data
│
├─ Step 4: Canvas API Communication
│  └─ core/client.py - make_canvas_request()
│     ├─ Build HTTP request
│     │  ├─ URL: https://canvas.example.com/api/v1/users/self
│     │  ├─ Headers: Authorization: Bearer {token}
│     │  └─ Method: GET
│     ├─ Execute async HTTP call (via httpx)
│     ├─ Parse JSON response
│     └─ Return data to tool
│
├─ Step 5: Data Processing
│  └─ Tool formats results
│     ├─ Filter duplicates
│     ├─ Calculate days until due
│     ├─ Sort by priority
│     └─ Convert to readable format
│
├─ Step 6: Response Construction
│  └─ Tool returns result object
│     ├─ Status: success/error
│     ├─ Data: Array of assignments
│     └─ Metadata: Total count, filtered count
│
├─ Step 7: MCP Protocol Response
│  └─ FastMCP encodes response
│     └─ JSON-RPC response with result
│
└─ Step 8: Client Reception
   └─ Claude Desktop receives response
      └─ Presents to user in conversational format
```

## Key Function Calls

| Function | Module | Purpose | API Calls |
|----------|--------|---------|-----------|
| `get_my_upcoming_assignments()` | student_tools | Query upcoming assignments | /users/self, /courses/*/assignments |
| `make_canvas_request()` | core/client | HTTP wrapper | httpx.get/post |
| `parse_config()` | core/config | Load credentials | (none) |
| `log_*()` | core/logging | Log events | (none) |

## Multi-Tool Workflow Example: "Grade all submissions for Assignment 5"

```
User Request: "Grade Assignment 5 - John got 95, Sarah got 87, etc."
│
├─ Tool 1: list_submissions()
│  ├─ Get assignment ID (Assignment 5)
│  └─ Fetch all student submissions
│     API: /courses/{id}/assignments/{id}/submissions
│
├─ Tool 2: bulk_grade_submissions()
│  ├─ Loop through submissions
│  ├─ For each student:
│  │  └─ Call PUT /submissions/{id}
│  │     ├─ posted_grade: 95
│  │     ├─ rubric_assessment: {...}
│  │     └─ comment: "Great work!"
│  └─ Return results
│
└─ Completion
   └─ Notify: "Graded 3 submissions"
```

## Parallel Execution: Code Execution Tool

For bulk operations (30+ items), use `execute_typescript()`:

```
User: "Download all course rosters to CSV"
│
├─ Analyze size: 500+ students
│  └─ Decision: Use TypeScript execution (99.7% token savings)
│
├─ Execute custom code:
│  └─ code_execution_tools.execute_typescript()
│     ├─ Receive JavaScript code from LLM
│     ├─ Parse code using safe parser
│     ├─ Execute in sandboxed environment
│     │  ├─ Loop through all courses
│     │  ├─ Fetch enrollments in parallel
│     │  ├─ Aggregate data
│     │  └─ Format as CSV
│     └─ Return results
│
└─ Deliver CSV file to user
```

## Error Handling Flow

### Canvas API Error (401 Unauthorized)

```
make_canvas_request()
  │
  └─ Response: 401 Unauthorized
     │
     ├─ Check error type
     │  └─ Invalid token or expired
     │
     └─ Propagate to tool
        │
        ├─ Tool catches error
        │
        └─ Return error response
           │
           └─ Log error message
              └─ User sees: "Authentication failed. Check API token."
```

### Tool Input Validation

```
Tool receives user input
  │
  ├─ Validate course ID format
  ├─ Validate assignment ID exists
  └─ Validate date ranges
     │
     └─ If validation fails
        └─ Return error immediately (no API call)
           └─ User sees: "Invalid assignment ID: 'xyz'"
```

## Dependency Resolution Example

### Request: Get course with assignments AND rubrics

```
Client Request: {tool: "get_course_details", args: {id: 123}}
│
├─ Tool: get_course_details()
│  ├─ Call 1: GET /courses/{id}
│  │  └─ Course info (name, code, syllabus)
│  │
│  ├─ Call 2: GET /courses/{id}/assignments
│  │  └─ Assignment list
│  │
│  └─ Call 3: GET /courses/{id}/rubrics
│     └─ Rubric definitions
│
├─ Aggregate results
│  └─ Combine all API responses
│
└─ Return combined object
   └─ Client receives unified course view
```

## Performance Characteristics

### Request Latency by Tool Type

| Tool Type | API Calls | Latency | Limiting Factor |
|-----------|-----------|---------|-----------------|
| User info | 1 | 100ms | Canvas API |
| Assignment list | 1-5 | 200-500ms | # courses |
| Submission list | 1 | 200ms | Canvas API |
| Bulk operations | 10+ | 1-5s | # requests |
| Code execution | 1 | 2-10s | Code complexity |

### Concurrency Management

```
max_concurrent = 5
  └─ Send 5 API requests in parallel
     ├─ Request 1: /courses/1/assignments
     ├─ Request 2: /courses/2/assignments
     ├─ Request 3: /courses/3/assignments
     ├─ Request 4: /courses/4/assignments
     └─ Request 5: /courses/5/assignments
     
     Once all 5 complete, send next batch
```

## Tool to Tool Communication

Canvas MCP tools are independent - no tool calls another tool. Instead:

```
Client can call multiple tools sequentially:

1. Call get_my_courses()
   └─ Receive course list
   
2. Call get_course_details(course_id)
   └─ Receive course details
   
3. Call list_assignments(course_id)
   └─ Receive assignments
   
4. Call list_submissions(assignment_id)
   └─ Receive submissions
```

Each step depends on output of previous step, orchestrated by the client.

