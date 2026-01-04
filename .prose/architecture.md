# OpenProse Architecture

## High-Level System Design

```
┌─────────────────────────────────────────────────────────┐
│                   User Interface Layer                   │
│        (CLI Commands, Interactive Prompts)               │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────┐
│              Workflow Orchestration Layer                │
│  - Workflow parsing and validation                       │
│  - Dependency resolution                                 │
│  - Step execution scheduling                             │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────┐
│              Execution Engine Layer                      │
│  - Step execution                                        │
│  - Action dispatch                                       │
│  - Output handling                                       │
│  - Error management                                      │
└────────────────┬────────────────────────────────────────┘
                 │
        ┌────────┴─────────┐
        │                  │
┌───────▼──────┐   ┌──────▼────────┐
│ State Store  │   │ File System    │
│ - Registry   │   │ - Workflows    │
│ - Telemetry  │   │ - Outputs      │
└──────────────┘   └───────────────┘
```

## Component Architecture

### 1. **Configuration Layer** (`.claude/` directory)
- **settings.local.json** - Plugin and permission configuration
- **Purpose**: Bootstrap and permissions management
- **Responsibilities**: 
  - Enable/disable plugins
  - Set permission scope
  - User preferences

### 2. **Workflow Registry** (`.prose/state.json`)
- **Purpose**: Central workflow management
- **Responsibilities**:
  - Track all workflows
  - Store telemetry preferences
  - Record initialization status
  - Maintain workflow metadata

### 3. **Workflow Definitions** (`.prose/*.prose` files)
- **Format**: HCL-like workflow DSL
- **Structure**:
  - Workflow metadata (name, version, description)
  - Steps with actions and dependencies
  - Input/output specifications
  - Concurrency settings

### 4. **Execution Modules** (Conceptual)
- **WorkflowParser**: Parse .prose file format
- **DependencyResolver**: Build execution DAG
- **StepExecutor**: Execute individual steps
- **ActionDispatcher**: Route actions to handlers
- **OutputAggregator**: Combine step results

## Data Flow

### Workflow Execution Pipeline

```
.prose file
    │
    ├─ Parse: HCL syntax → Internal representation
    │
    ├─ Validate: Check syntax and structure
    │
    ├─ Build DAG: Resolve dependencies
    │
    ├─ Execute: Run steps in topological order
    │  ├─ Step N: Execute action
    │  ├─ Output: Write markdown file
    │  └─ State: Update registry
    │
    └─ Aggregate: Combine all outputs
        └─ Return results to user
```

## Key Abstractions

| Abstraction | Purpose | Implementation |
|-------------|---------|-----------------|
| **Workflow** | Executable automation task | `.prose` file with steps |
| **Step** | Atomic unit of work | Named block with action |
| **Action** | Operation type | `analyze:*`, `log`, etc. |
| **Dependency** | Execution constraint | `depends_on` field |
| **Output** | Result artifact | Markdown file in directory |

## Integration Points

```
OpenProse
    │
    ├─ Plugin System
    │  └─ Claude Code integration
    │
    ├─ File System
    │  ├─ .prose/ directory structure
    │  └─ Output file generation
    │
    └─ CLI Interface
       ├─ Command dispatch
       └─ User interaction
```

## Scalability Considerations

- **Sequential Execution**: Steps run in dependency order
- **Parallel Capability**: Steps with `parallel: true` can run concurrently
- **Concurrency Control**: Configurable via `concurrency` field
- **State Management**: Persistent registry for long-running workflows
- **Output Organization**: Structured markdown files for easy parsing

## Security & Privacy

- **Telemetry Toggle**: User control via state.json
- **Permissions Model**: Configured in settings.local.json
- **Isolation**: Workflows operate in isolated sandbox
- **Audit Trail**: Execution logged in state registry

