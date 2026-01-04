# Flow Trace: Workflow Execution

## Typical User Request: Execute Workflow

### Trace Through System

```
User: "Run explain-codebase workflow"
│
├─ Step 1: Workflow Lookup
│  └─ Search .prose/state.json
│     └─ Find "explain-codebase" in workflows[]
│
├─ Step 2: Load Workflow Definition
│  └─ Read .prose/explain-codebase.prose
│     ├─ Parse workflow block
│     ├─ Load 5 analysis steps
│     └─ Build dependency graph
│
├─ Step 3: Initialize Execution Context
│  └─ Create execution environment
│     ├─ Set working directory
│     ├─ Initialize step tracking
│     └─ Prepare output handlers
│
├─ Step 4: Execute Step Pipeline
│  │
│  ├─ Step 1: map-structure
│  │  ├─ Action: analyze:codebase
│  │  └─ Output: codebase-map.md
│  │
│  ├─ Step 2: find-entry-point [depends on map-structure]
│  │  ├─ Action: analyze:entry-point
│  │  └─ Output: entry-point.md
│  │
│  ├─ Step 3: trace-flow [depends on find-entry-point]
│  │  ├─ Action: analyze:flow
│  │  └─ Output: flow-trace.md
│  │
│  ├─ Step 4: document-architecture [depends on trace-flow]
│  │  ├─ Action: analyze:architecture
│  │  └─ Output: architecture.md
│  │
│  └─ Step 5: identify-patterns [depends on document-architecture]
│     ├─ Action: analyze:patterns
│     └─ Output: patterns.md
│
├─ Step 5: Aggregate Results
│  └─ Combine all markdown outputs
│     ├─ codebase-map.md
│     ├─ entry-point.md
│     ├─ flow-trace.md
│     ├─ architecture.md
│     └─ patterns.md
│
└─ Step 6: Complete Workflow
   ├─ Update .prose/state.json
   │  └─ Mark workflow as completed
   └─ Return success status to user
```

## Key Function Calls

| Function | Module | Purpose |
|----------|--------|---------|
| `WorkflowLookup()` | prose-registry | Find workflow by name |
| `LoadWorkflow()` | prose-parser | Parse .prose file |
| `ExecuteStep()` | prose-executor | Run individual step |
| `AnalyzeCodebase()` | prose-analyzer | Map structure |
| `FindEntryPoint()` | prose-analyzer | Locate bootstrap |
| `TraceFlow()` | prose-analyzer | Trace execution |
| `DocumentArchitecture()` | prose-analyzer | Write overview |
| `IdentifyPatterns()` | prose-analyzer | Extract conventions |
| `AggregateResults()` | prose-output | Combine outputs |

## Dependency Chain

```
map-structure
    ↓
find-entry-point
    ↓
trace-flow
    ↓
document-architecture
    ↓
identify-patterns
    ↓
[Complete]
```

## Error Handling Flow

```
Step Execution
  ├─ If SUCCESS → Continue to next dependent step
  ├─ If WARN → Log warning, continue
  └─ If ERROR → 
     ├─ Log error details
     ├─ Skip dependent steps
     └─ Return partial results
```

