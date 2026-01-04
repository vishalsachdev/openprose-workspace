# Design Patterns & Conventions

## Architectural Patterns Used

### 1. **Declarative Configuration Pattern**
```prose
workflow "name" {
  step "step-name" {
    action = "action:type"
    depends_on = ["previous-step"]
  }
}
```
**Purpose**: Express workflows declaratively rather than imperatively  
**Benefit**: Human-readable, easy to understand flow without code logic

### 2. **State Registry Pattern**
**File**: `.prose/state.json`
- Central source of truth for workflow state
- Persistent across executions
- Enables workflow resumption and history tracking

### 3. **Plugin Architecture**
**File**: `.claude/settings.local.json`
```json
"enabledPlugins": {
  "open-prose@prose": true
}
```
**Pattern**: Modular, composable plugin system  
**Benefit**: Mix-and-match capabilities, selective loading

### 4. **Separation of Concerns**
```
.claude/          ← Configuration & Plugins
  └─ settings.local.json
  
.prose/           ← Workflows & State
  ├─ state.json
  └─ *.prose files
```
**Pattern**: Clear boundaries between configuration and workflow  
**Benefit**: Easy to manage, understand, and extend

### 5. **DAG (Directed Acyclic Graph) Execution**
```
step1 → step2 → step3 → step4 → step5
         ↓         ↓       ↓
      (serial dependency chain)
```
**Pattern**: Dependency resolution for execution ordering  
**Benefit**: Parallelizable when dependencies allow

## Naming Conventions

### File Naming
| Type | Convention | Example |
|------|-----------|---------|
| Workflow files | `{action}-{purpose}.prose` | `explain-codebase.prose` |
| Output files | `{step-name}.md` | `codebase-map.md` |
| State files | `state.json` | `state.json` |

### Identifiers
- **Workflow names**: kebab-case, descriptive
  - ✅ `explain-codebase`
  - ✅ `file-processor`
  - ❌ `explainCodebase`, `EXPLAIN_CODEBASE`

- **Step names**: kebab-case, action-oriented verbs
  - ✅ `map-structure`, `find-entry-point`
  - ❌ `step1`, `s1`

- **Action names**: `namespace:action` format
  - ✅ `analyze:codebase`, `file:validate`, `http:fetch`
  - ❌ `codebase_analysis`, `validate_file`

### Variable Naming
- **Directories**: lowercase with hyphens
  - ✅ `.prose`, `.claude`, `examples/`
  - ❌ `.Prose`, `.CLAUDE`

- **JSON keys**: snake_case
  - ✅ `first_time`, `depends_on`, `created_at`
  - ❌ `firstName`, `DependsOn`

## Code Organization Patterns

### Workflow Structure Best Practices

```prose
workflow "workflow-name" {
  # 1. Metadata section
  description = "Clear purpose statement"
  version = "1.0"
  
  # 2. Configuration section
  concurrency = 2
  timeout = "10m"
  
  # 3. Input/Output section
  input {
    directory = "./data"
    pattern = "*.json"
  }
  
  # 4. Steps section (in dependency order)
  step "first-step" {
    action = "action:type"
  }
  
  step "second-step" {
    action = "action:type"
    depends_on = ["first-step"]
  }
}
```

### Output File Structure
**Convention**: Each step writes one markdown file  
**Pattern**: Structured headers with tables/code blocks  
**Benefit**: Easy parsing, consistent format

```markdown
# Section Title
## Subsection
### Details
- Bullet points
- Key information

| Header | Information |
|--------|-------------|
| Key | Value |

\`\`\`
code block
\`\`\`
```

## Error Handling Conventions

### State Management
- **Update state** after each significant action
- **Persist progress** to enable recovery
- **Log errors** with context for debugging

### Workflow Execution
- **Fail fast**: Stop on first critical error
- **Graceful degradation**: Continue with warnings
- **Fallback behavior**: Have reasonable defaults

## Extension Points

### Adding New Actions

```prose
step "my-step" {
  action = "new:action"
  param1 = "value"
  param2 = "value"
}
```

**Convention**: Actions follow `namespace:action` pattern  
**Process**:
1. Define action in executor
2. Register in dispatcher
3. Document in workflow guide
4. Provide example in templates

### Adding Plugins

```json
{
  "enabledPlugins": {
    "custom-plugin@namespace": true
  }
}
```

**Convention**: `name@namespace` format  
**Process**:
1. Install plugin package
2. Enable in settings.local.json
3. Update permissions.allow list
4. Document in README

## Documentation Conventions

### Workflow Documentation
- **Header**: Descriptive title + action
- **Description**: Single sentence purpose
- **Steps**: Listed with action types
- **Examples**: Real-world usage patterns

### Code Comments
- **Use**: Explain "why", not "what"
- **Frequency**: Minimal, only for complex logic
- **Style**: Markdown in documentation, not inline

## Testing Conventions

### Workflow Validation
- **Schema validation**: Check .prose syntax
- **Dependency resolution**: Verify DAG is acyclic
- **Dry-run**: Execute without side effects
- **Example**: `hello-world.prose` as baseline test

## Future Contributor Guidelines

1. **Follow naming conventions** rigorously
2. **Keep workflows focused** - one responsibility per workflow
3. **Minimize step count** - prefer 3-7 steps, max 10
4. **Document decisions** - add comments for non-obvious choices
5. **Test new features** - use example workflows
6. **Update state schema** when adding capabilities
7. **Maintain backward compatibility** when possible

## Pattern Evolution

As the system grows, watch for emerging patterns in:
- Common step sequences
- Repeated action combinations
- Error conditions and recovery
- Performance bottlenecks

Consider formalizing frequently-used patterns as reusable templates.

