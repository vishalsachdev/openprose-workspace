# Canvas MCP - Design Patterns & Conventions

## Architectural Patterns

### 1. **Tool Registration Pattern**
```python
# Each tool module implements:
def register_course_tools(mcp: FastMCP) -> None:
    @mcp.tool()
    def get_course_details(course_id: str) -> dict:
        """Get detailed course information."""
        # Implementation
        return result
    
    @mcp.tool()
    def list_courses() -> list:
        """List all courses for current user."""
        # Implementation
        return result
```

**Purpose**: Modular registration of related tools  
**Benefit**: Easy to add/remove tools, clear organization by responsibility

### 2. **Async/Await Pattern**
```python
async def make_canvas_request(method: str, endpoint: str) -> dict:
    """Make async Canvas API request."""
    async with httpx.AsyncClient() as client:
        response = await client.request(method, url, headers=headers)
        return response.json()
```

**Purpose**: Non-blocking I/O for multiple concurrent requests  
**Benefit**: Handle 5+ concurrent API calls without thread overhead

### 3. **Pydantic Validation Pattern**
```python
from pydantic import BaseModel, ValidationError

class CanvasConfig(BaseModel):
    api_url: str
    api_token: str
    mcp_server_name: str = "canvas-mcp"
    
    class Config:
        env_prefix = "CANVAS_"
```

**Purpose**: Type-safe configuration with automatic validation  
**Benefit**: Catch configuration errors at startup, not runtime

### 4. **Tool Dispatcher Pattern**
```python
# In FastMCP, tools are automatically dispatched:
@mcp.tool()
def some_tool(param1: str) -> dict:
    """Tool docstring used as description."""
    return {"result": "data"}

# FastMCP automatically:
# - Registers tool with MCP protocol
# - Parses incoming requests
# - Validates parameters
# - Calls handler function
# - Formats response
```

**Purpose**: Declarative tool registration  
**Benefit**: Minimal boilerplate, MCP protocol handling automated

### 5. **Canvas Client Abstraction**
```python
# All Canvas API calls go through:
response = await make_canvas_request(
    "get",
    "/courses/123/assignments",
    params={"per_page": 100}
)

# Advantages:
# - Single point for auth header injection
# - Centralized error handling
# - Automatic retries
# - Request logging
```

**Purpose**: Centralized API communication  
**Benefit**: Easy to change auth method, add retry logic, debug requests

## Naming Conventions

### Tool Naming
| Pattern | Example | Use Case |
|---------|---------|----------|
| `get_*` | `get_course_details` | Retrieve single resource |
| `list_*` | `list_courses` | Retrieve collection |
| `create_*` | `create_announcement` | Create new resource |
| `update_*` | `update_assignment` | Modify resource |
| `delete_*` | `delete_discussion_topic` | Remove resource |
| `search_*` | `search_canvas_tools` | Search functionality |
| `bulk_*` | `bulk_grade_submissions` | Batch operations |
| `execute_*` | `execute_typescript` | Execute code |

### File Organization
```
tools/
├── course_tools.py           # Courses, course settings
├── assignment_tools.py       # Assignments, submissions
├── student_tools.py          # Student-specific endpoints
├── discussion_tools.py       # Discussion forums
├── messaging_tools.py        # Direct messages
├── rubric_tools.py           # Rubrics
├── peer_review_tools.py      # Peer review system
├── accessibility_tools.py    # Accessibility features
├── discovery_tools.py        # Tool discovery
├── code_execution_tools.py   # TypeScript execution
└── __init__.py               # Tool registration hub
```

**Convention**: One tool module per feature area (course, assignment, etc)  
**Benefit**: Easy to locate tools, clear separation of concerns

### Module Structure
```python
# Every tool module follows pattern:

from .mcp import FastMCP
from ..core.client import make_canvas_request

def register_course_tools(mcp: FastMCP) -> None:
    """Register all course-related tools."""
    
    @mcp.tool()
    def get_course_details(...) -> dict:
        """Tool docstring."""
        # Implementation
    
    @mcp.tool()
    def list_courses(...) -> list:
        """Tool docstring."""
        # Implementation

    # No explicit return - decorator handles registration
```

## Data Flow Patterns

### Tool Implementation Pattern
```python
@mcp.tool()
def get_my_upcoming_assignments(days_ahead: int = 7) -> dict:
    """
    Get assignments due within N days.
    
    Args:
        days_ahead: Number of days to look ahead (default: 7)
    
    Returns:
        dict with "assignments" list and "total_count"
    """
    # 1. Input validation
    if days_ahead < 1 or days_ahead > 365:
        raise ValueError("days_ahead must be 1-365")
    
    # 2. Get current user
    user = await make_canvas_request("get", "/users/self")
    user_id = user["id"]
    
    # 3. Get user's courses
    courses = await make_canvas_request(
        "get", 
        f"/users/{user_id}/courses",
        params={"per_page": 100}
    )
    
    # 4. Collect assignments from all courses
    assignments = []
    for course in courses:
        course_assignments = await make_canvas_request(
            "get",
            f"/courses/{course['id']}/assignments"
        )
        assignments.extend(course_assignments)
    
    # 5. Filter by due date
    cutoff_date = datetime.now() + timedelta(days=days_ahead)
    filtered = [
        a for a in assignments
        if a.get("due_at") and 
           datetime.fromisoformat(a["due_at"]) <= cutoff_date
    ]
    
    # 6. Sort by due date
    filtered.sort(key=lambda a: a["due_at"])
    
    # 7. Return structured response
    return {
        "assignments": filtered,
        "total_count": len(filtered),
        "days_ahead": days_ahead
    }
```

**Key Points**:
- Validate inputs first
- Make minimal API calls (batch when possible)
- Filter/process in Python (avoid N+1 queries)
- Return structured data
- Include metadata (count, filters applied)

## Error Handling Patterns

### API Error Handling
```python
async def make_canvas_request(method: str, endpoint: str) -> dict:
    """Canvas API request with error handling."""
    try:
        response = await client.request(method, url, headers=headers)
        
        if response.status_code == 401:
            raise AuthenticationError("Invalid Canvas token")
        elif response.status_code == 403:
            raise AuthorizationError("Access denied")
        elif response.status_code == 404:
            raise NotFoundError(f"Resource not found: {endpoint}")
        elif response.status_code >= 500:
            raise CanvasServerError(f"Canvas API error: {response.status}")
        
        return response.json()
        
    except httpx.TimeoutException:
        raise CanvasTimeoutError("Canvas API request timed out")
    except httpx.RequestError as e:
        raise CanvasConnectionError(f"Connection failed: {e}")
```

**Convention**: Specific exception types for different errors  
**Benefit**: Tool handlers can catch and respond appropriately

### Tool Error Responses
```python
@mcp.tool()
def get_course_details(course_id: str) -> dict:
    """Get course details or error."""
    try:
        # Implementation
        return {"status": "success", "data": course}
    except AuthenticationError as e:
        return {
            "status": "error",
            "error": "authentication_failed",
            "message": str(e)
        }
    except NotFoundError as e:
        return {
            "status": "error", 
            "error": "not_found",
            "message": f"Course {course_id} not found"
        }
```

## Concurrency Patterns

### Parallel API Requests
```python
# Multiple courses simultaneously:
import asyncio

courses = [...100 course ids...]

# Make 5 parallel requests, then next batch:
BATCH_SIZE = 5
for i in range(0, len(courses), BATCH_SIZE):
    batch = courses[i:i+BATCH_SIZE]
    tasks = [
        make_canvas_request("get", f"/courses/{cid}/assignments")
        for cid in batch
    ]
    results = await asyncio.gather(*tasks)
    # Process results
```

**Pattern**: Batch with max_concurrent limit  
**Benefit**: Balance parallelism with Canvas API rate limits

## Testing Patterns

### Tool Testing
```python
import pytest
from unittest.mock import AsyncMock, patch

@pytest.mark.asyncio
async def test_get_course_details():
    """Test course details tool."""
    with patch('canvas_mcp.core.client.make_canvas_request') as mock:
        mock.return_value = {
            "id": 123,
            "name": "Test Course"
        }
        
        result = await get_course_details("123")
        
        assert result["status"] == "success"
        assert result["data"]["name"] == "Test Course"
        mock.assert_called_once()
```

**Pattern**: Mock Canvas API, test tool logic independently  
**Benefit**: Fast tests, no external dependencies

## Documentation Patterns

### Tool Documentation
```python
@mcp.tool()
def bulk_grade_submissions(
    assignment_id: str,
    grades: dict[str, float]
) -> dict:
    """
    Grade multiple submissions at once.
    
    This tool is designed for educators grading assignments in bulk.
    It's most efficient for 10-100 submissions at a time.
    
    Args:
        assignment_id: Canvas assignment ID (e.g., "12345")
        grades: Dict mapping student IDs to grades
                Example: {"student_1": 95.5, "student_2": 87.0}
    
    Returns:
        dict with:
            - "status": "success" or "error"
            - "graded_count": number of submissions graded
            - "failed": list of student IDs that failed
            - "message": summary message
    
    Raises:
        ValueError: If assignment_id is invalid
        AuthorizationError: If user lacks grading permission
    
    Example:
        result = await bulk_grade_submissions(
            assignment_id="12345",
            grades={"123": 95, "124": 87}
        )
    """
```

**Convention**: Comprehensive docstrings with Args, Returns, Raises, Example  
**Benefit**: Auto-generated help, clear tool descriptions in MCP

## Extension Patterns

### Adding a New Tool Category
```
1. Create new file: src/canvas_mcp/tools/feature_tools.py

2. Implement registration function:
   def register_feature_tools(mcp: FastMCP) -> None:
       @mcp.tool()
       def feature_operation_1(...) -> dict:
           ...
       
       @mcp.tool()
       def feature_operation_2(...) -> dict:
           ...

3. In tools/__init__.py, add:
   from .feature_tools import register_feature_tools
   
   # In __all__:
   "register_feature_tools"

4. In server.py, add to register_all_tools():
   register_feature_tools(mcp)
```

### Adding Dependencies
```
1. Add to pyproject.toml [project.dependencies]:
   "new-library>=1.0.0"

2. Update imports in affected modules

3. Update tests:
   - Add to test fixtures
   - Mock external calls
   - Test error cases

4. Document in README:
   - Why dependency added
   - What it enables
   - Any configuration needed
```

## Code Quality Patterns

### Type Hints
```python
# All parameters and returns must be typed:
async def get_assignments(
    course_id: str,
    include_all: bool = False
) -> list[dict[str, Any]]:
    """Get assignments for a course."""
    ...

# Use type hints for better IDE support and mypy checking
```

### Linting & Formatting
- **Code formatter**: black (88 character line length)
- **Linter**: ruff (E, W, F, I, B, C4, UP rules)
- **Type checker**: mypy (strict mode)
- **CI**: Pre-commit hooks enforce all three

### Documentation Comments
```python
# Use docstrings for public APIs only
def public_function() -> str:
    """Brief description.
    
    Longer explanation if needed.
    
    Args:
        param: Description
    
    Returns:
        Description of return value
    """

# Use inline comments sparingly, only for "why" not "what"
# Variable names should be self-documenting
assignments = [a for a in course_assignments if a["due_at"]]  # Filter out no-due-date
```

## Performance Optimization Patterns

### 1. **Minimize API Calls**
```python
# Bad: N+1 problem
for course in courses:
    course_data = await make_canvas_request("get", f"/courses/{course['id']}")
    # Requests 1 + N

# Good: Batch operations
# Canvas API returns course details in list endpoint
courses = await make_canvas_request("get", "/courses", params={"per_page": 100})
# Request 1
```

### 2. **Use Code Execution for Bulk Operations**
```python
# Inefficient: 100 MCP tool calls for 100 submissions
for student_id in student_ids:
    await bulk_grade_submissions(assignment_id, {student_id: grade})

# Efficient: Use execute_typescript for bulk (saves 99% tokens)
code = """
  const grades = {student_1: 95, student_2: 87, ...};
  // Custom batch logic here
"""
await execute_typescript(code)
```

## Future Contributor Guidelines

1. **Follow established patterns** - Use existing tools as templates
2. **Type hint everything** - Enables IDE support and mypy validation  
3. **Write comprehensive docstrings** - Tools need clear descriptions
4. **Test with mocking** - Don't hit real Canvas API
5. **Consider pagination** - Canvas returns 10 items per page by default
6. **Handle errors gracefully** - Return error dict, not exceptions
7. **Document Canvas API quirks** - Note any unexpected behaviors
8. **Keep tools focused** - One primary task per tool
9. **Use async/await** - All I/O must be async
10. **Profile for performance** - Monitor API call count and latency

