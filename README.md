# OpenProse Test Workspace

A testing and demonstration environment for [OpenProse](https://github.com/openprose/prose), a workflow orchestration system for analyzing and documenting codebases.

## About This Project

**openprose-test** serves as a sandbox for exploring OpenProse capabilities:

- 🔍 **Codebase Analysis**: Automated analysis of local and remote repositories
- 📝 **Documentation Generation**: Progressive documentation through 5-step workflow
- 🔄 **Workflow Orchestration**: Declarative HCL-like `.prose` syntax with dependency management
- 🌐 **Remote Analysis**: GitHub API-based analysis without cloning repositories

## Quick Start

### Prerequisites
- Claude Code with OpenProse plugin enabled
- Access to `.prose/` directory structure

### Run Codebase Analysis

The main workflow `explain-codebase.prose` analyzes any codebase and generates 5 documentation files:

```bash
# Workflow runs automatically when invoked
# Results saved to .prose/ directory with markdown outputs:
# - codebase-map.md        (directory structure)
# - entry-point.md         (initialization sequence)
# - flow-trace.md          (request execution flow)
# - architecture.md        (system design)
# - patterns.md            (design patterns)
```

### Create Custom Workflows

Create new `.prose/*.prose` files using the declarative workflow syntax:

```prose
workflow "my-analysis" {
  description = "Custom analysis workflow"
  version = "1.0"

  step "step-1" {
    action = "analyze:codebase"
    description = "Analyze code structure"
    output = "analysis-results.md"
  }
}
```

See `.prose/examples/` for additional workflow templates.

## Project Structure

```
openprose-test/
├── .prose/                          # OpenProse persistent workspace
│   ├── state.json                   # Workflow registry
│   ├── *.prose                      # Workflow definitions
│   ├── examples/                    # Example workflows
│   ├── *.md                         # Generated documentation
│   └── canvas-mcp/                  # Remote analysis results
├── .claude/
│   └── settings.local.json          # Plugin configuration
├── CLAUDE.md                        # Development guidance
└── README.md                        # This file
```

## Documentation

- **[CLAUDE.md](./CLAUDE.md)** - Development guidance for Claude Code instances
  - OpenProse architecture overview
  - Workflow system explanation
  - Common development tasks
  - Plugin configuration details

- **.prose/codebase-map.md** - Structure analysis of openprose-test itself
- **.prose/canvas-mcp/** - Analysis of canvas-mcp repository (example)

## Workflows

### Main Workflow: explain-codebase

Progressive 5-step analysis of codebases:

1. **map-structure** - Directory layout and key files
2. **find-entry-point** - Bootstrap sequence and initialization
3. **trace-flow** - Typical request execution path
4. **document-architecture** - System design and components
5. **identify-patterns** - Design patterns and conventions

### Example Workflows

- **hello-world.prose** - Simple starter with logging
- **file-processor.prose** - Batch file transformation
- **parallel-tasks.prose** - Concurrent execution with dependencies

## Features

✅ **File-Based State Management**
- All workflow state persists to `.prose/state.json`
- Fully portable, no external database

✅ **Declarative Workflow Definition**
- Simple HCL-like syntax for non-programmers
- Dependency-based execution ordering (DAG model)

✅ **Remote Codebase Analysis**
- GitHub API-based exploration
- No repository cloning required
- Works with public repositories

✅ **Modular Architecture**
- Separate tool modules for each feature area
- Easy to extend with new analysis steps

## About OpenProse

**OpenProse** is a new workflow orchestration system designed for:
- Analyzing unfamiliar codebases
- Generating documentation
- Orchestrating multi-step processes
- Educational and exploratory workflows

For more information and the latest updates, visit the official repository:

👉 **[github.com/openprose/prose](https://github.com/openprose/prose)**

## Configuration

### Telemetry
Currently disabled for privacy. To modify:
- Edit `.prose/state.json` and change `"telemetry": false`
- Or run the initialization workflow again

### Output Style
- Set to "Explanatory" for educational depth
- Configured in `.claude/settings.local.json`

### Plugin Settings
- OpenProse plugin enabled: `open-prose@prose`
- Permissions configured for filesystem inspection
- See `.claude/settings.local.json` for full configuration

## Future Enhancements

Potential additions to explore:

- Workflow caching and versioning
- Real-time progress reporting
- Conditional step execution
- Multi-repository batch analysis
- HTML/PDF output generation
- Custom analysis templates
- Integration with other tools

## License

This test workspace demonstrates OpenProse capabilities. See the [OpenProse repository](https://github.com/openprose/prose) for project licensing and terms.

## Getting Help

- 📚 See [CLAUDE.md](./CLAUDE.md) for detailed development guidance
- 🔗 Visit [OpenProse Repository](https://github.com/openprose/prose) for official documentation
- 📖 Check `.prose/*/` directories for generated analysis examples

---

**Created**: January 4, 2026
**OpenProse Version**: Latest (v1.0+)
**Status**: Active testing and demonstration workspace
