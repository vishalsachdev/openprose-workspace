# Codebase Structure Map

## Project Overview
**Project**: openprose-test  
**Type**: OpenProse VM Test Environment  
**Status**: Initial Setup

## Directory Structure

```
openprose-test/
├── .claude/
│   ├── settings.local.json    # Claude Code plugin configuration
│   └── hooks/                 # (Optional) Custom hook handlers
└── .prose/
    ├── state.json             # Workflow state and registry
    ├── examples/              # Example workflows
    │   ├── hello-world.prose
    │   ├── file-processor.prose
    │   └── parallel-tasks.prose
    └── explain-codebase.prose # Current workflow
```

## Key Files

| File | Purpose | Status |
|------|---------|--------|
| `.prose/state.json` | Workflow registry and telemetry settings | ✅ Active |
| `.prose/explain-codebase.prose` | Codebase analysis workflow | ✅ Ready |
| `.claude/settings.local.json` | Plugin configuration | ✅ Configured |

## Project Type Classification

- **Category**: Testing/Demo Environment
- **Primary Use**: OpenProse VM Bootstrap
- **Configuration**: Plugin-driven via settings.local.json

## Development Status

- Initial setup phase
- Telemetry: Disabled
- Workflows: 1 custom, 3 examples
- Ready for: Workflow execution and testing

