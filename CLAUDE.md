# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

**openprose-test** is an OpenProse VM testing and demonstration workspace. It serves as a sandbox for exploring the OpenProse workflow system and analyzing both local and remote codebases using the `explain-codebase` workflow pattern.

### What OpenProse Is

OpenProse is a workflow orchestration system that:
- Defines executable workflows using HCL-like `.prose` syntax
- Organizes work into sequential or parallel steps with dependencies
- Persists state and workflow definitions to `.prose/` directory
- Supports remote codebase analysis via GitHub API (no cloning required)

### Current State

- ✅ OpenProse VM initialized with telemetry disabled
- ✅ `explain-codebase.prose` workflow created and tested
- ✅ 3 example workflows available (hello-world, file-processor, parallel-tasks)
- ✅ Canvas MCP repository analyzed (56KB documentation generated)

---

## OpenProse Workflow System

### Directory Structure

```
openprose-test/
├── .prose/                          # OpenProse persistent workspace
│   ├── state.json                   # Workflow registry & metadata
│   ├── *.prose                      # Workflow definitions
│   ├── examples/                    # Example templates
│   │   ├── hello-world.prose
│   │   ├── file-processor.prose
│   │   └── parallel-tasks.prose
│   ├── *.md                         # Analysis output (openprose-test)
│   └── canvas-mcp/                  # Remote analysis results
│       └── *.md                     # Documentation for canvas-mcp repo
├── .claude/
│   └── settings.local.json          # Plugin configuration
└── .claude-flow/                    # Claude Flow metadata (auto-generated)
```

### Workflow Format (.prose Files)

Workflows use a declarative HCL-like syntax:

```prose
workflow "workflow-name" {
  description = "Purpose of this workflow"
  version = "1.0"

  step "step-name" {
    action = "action:type"
    description = "What this step does"
    depends_on = ["previous-step"]  # Optional: execution order
    output = "output-file.md"        # Optional: output destination
  }
}
```

**Key concepts:**
- Each `step` is an atomic unit with an `action` type
- `depends_on` creates execution ordering (DAG-based)
- Steps can run sequentially or in parallel based on dependencies
- Outputs are typically markdown files for documentation

### Available Workflows

#### 1. `explain-codebase.prose` (Main Workflow)
Analyzes codebases (local or remote) through 5 progressive steps:

| Step | Purpose | Output |
|------|---------|--------|
| `map-structure` | Directory layout and key files | codebase-map.md |
| `find-entry-point` | Bootstrap sequence and initialization | entry-point.md |
| `trace-flow` | Typical request execution path | flow-trace.md |
| `document-architecture` | System design and components | architecture.md |
| `identify-patterns` | Design patterns and conventions | patterns.md |

**Usage**: Run against local directory or provide GitHub URL for remote analysis

#### 2-4. Example Workflows
- `hello-world.prose` - Simple starter with logging
- `file-processor.prose` - Batch file transformation example
- `parallel-tasks.prose` - Concurrent execution with dependencies

---

## OpenProse Plugin Configuration

### Plugin Settings (`.claude/settings.local.json`)

```json
{
  "permissions": {
    "allow": [
      "mcp__filesystem__get_file_info",
      "mcp__filesystem__list_directory",
      "mcp__filesystem__search_files",
      "Skill(open-prose:prose-boot)"
    ]
  },
  "enabledPlugins": {
    "open-prose@prose": true
  },
  "outputStyle": "Explanatory"
}
```

**Key settings:**
- `open-prose@prose` plugin enabled (required for workflows)
- Permissions limited to filesystem inspection (security-first)
- Explanatory output style for educational context

### Workflow State (`.prose/state.json`)

Central registry for workflow metadata:
- `initialized`: Whether OpenProse has been set up
- `telemetry`: Privacy preference (currently disabled)
- `workflows[]`: Array of registered workflows with metadata
- `remote_analyses[]`: History of remote repository analyses

---

## Common Development Tasks

### Running the Explain-Codebase Workflow

**For local codebase analysis:**
```bash
# The workflow runs automatically when invoked
# It generates 5 markdown documents in .prose/
# describing structure, entry points, flow, architecture, and patterns
```

**For remote repository analysis:**
```bash
# Provide GitHub repository URL
# No cloning required - uses GitHub API for file inspection
# Results saved to .prose/{repo-name}/
```

### Creating a New Workflow

**Template:**
```prose
workflow "my-workflow" {
  description = "Purpose of workflow"
  version = "1.0"

  step "step-1" {
    action = "action:type"
    description = "First step"
    output = "step1-output.md"
  }

  step "step-2" {
    action = "action:type"
    description = "Second step"
    depends_on = ["step-1"]
    output = "step2-output.md"
  }
}
```

**Process:**
1. Create `.prose/my-workflow.prose` with above structure
2. Run workflow (manually or via OpenProse CLI)
3. Check `.prose/state.json` for execution results
4. Review generated markdown outputs

### Inspecting Workflow State

```bash
cat .prose/state.json
# Shows registered workflows, execution history, and metadata
```

---

## Architecture Insights

### OpenProse Architecture Patterns

**1. Declarative Workflow Definition**
- Workflows are data-driven, not code-driven
- Simple HCL syntax for non-programmers
- Dependencies specify execution order (DAG model)

**2. File-Based Persistence**
- All state lives in `.prose/` directory
- `state.json` is source of truth for workflow registry
- Markdown outputs are human-readable documentation
- No database needed, fully portable

**3. Modular Tool Architecture**
- Each workflow category in separate modules
- Tools registered via function decorators
- Tool discovery and execution handled by framework

**4. Step-Based Execution Model**
- Each step is independent with clear inputs/outputs
- Dependencies create execution ordering
- Steps can fail gracefully without blocking workflow

### Design Decisions

**Remote Analysis via GitHub API**
- No repository cloning required
- Reduces storage overhead
- Faster initial analysis
- API-based exploration matches OpenProse philosophy

**Telemetry Disabled**
- Privacy-first approach
- All telemetry decisions made at startup
- State persisted in `state.json`

**Explanatory Output Style**
- Educational context emphasized
- Verbose documentation generation
- Learning-focused workflow analysis

---

## Plugin System Overview

### OpenProse Plugin (`open-prose@prose`)

Provides the workflow execution engine and skill:

**Skill**: `open-prose:prose-boot`
- Initializes OpenProse on first use
- Detects returning users via `.prose/state.json`
- Prompts for telemetry preferences
- Loads example workflows
- Ready for immediate workflow execution

**Permissions**:
- Filesystem inspection (read-only)
- Workflow state management
- Output file generation

---

## Claude Code Hook Configuration

This repository includes a `.claude/hooks.json` file that overrides global safety hooks for this project:

**Disabled Hooks** (for better UX in development workflows):
- `git_add_block_hook` - Allows explicit `git add <file>` commands while still blocking dangerous wildcards
- `env_file_protection_hook` - Allows flexibility while `.gitignore` protects sensitive files

**Why**: The global safety hooks are very restrictive for typical development workflows. This project-level configuration balances safety with productivity by:
- Allowing explicit file staging (requires naming files specifically)
- Protecting .env files via `.gitignore` instead of runtime blocking
- Maintaining security through conscious action rather than blanket restrictions

---

## Future Enhancement Possibilities

**Workflow Enhancements:**
- Add caching layer for repeated analyses
- Implement workflow versioning and rollback
- Support conditional steps based on previous outputs
- Add workflow scheduling/automation

**Tool Additions:**
- Custom analysis actions beyond the 5 core steps
- Integration with other LLM providers
- Real-time workflow progress reporting
- Multi-repository batch analysis

**Documentation Generation:**
- Auto-generate HTML/PDF from markdown outputs
- Create comparison reports across multiple repos
- Build searchable documentation index
- Template-based custom output formats

---

## OpenProse Project Reference

This repository uses **OpenProse**, a new workflow orchestration system. For the latest features, updates, and official documentation:

**Official Repository**: https://github.com/openprose/prose

**Check periodically for:**
- New workflow actions and capabilities
- Plugin system enhancements
- Documentation updates
- Best practices for workflow design
- Community examples and templates

**Current Version Used**: Latest available (v1.0+)

---

## OpenProse Workflows vs. Direct Prompts

### Investigation for Next Session

**Question to explore**: How do OpenProse workflows compare to just entering a prompt for your typical use cases?

**Key comparison points to evaluate:**

1. **Reusability**
   - Can workflows be reused across projects?
   - Do direct prompts need to be retyped each session?
   - How does state persistence help/hinder?

2. **Composability**
   - Can workflows combine multiple analyses?
   - How do direct prompts handle multi-step tasks?
   - Are workflow dependencies easier/harder than prompt chaining?

3. **Documentation & Sharing**
   - Do `.prose` files serve as better documentation than prompt history?
   - Can workflows be shared more easily than prompts?
   - Are analysis results more discoverable in `.prose/`?

4. **Flexibility**
   - Are workflows more rigid than direct prompts?
   - Can workflows adapt to different input types?
   - When would a direct prompt be better?

5. **Cognitive Load**
   - Does the HCL syntax add friction vs. natural language?
   - Is declaring dependencies clearer than implicit ordering?
   - Do example workflows reduce learning time?

**Expected use cases to test:**
- Multi-step analysis tasks (current strength)
- One-off exploratory queries (might be better as direct prompts)
- Repeated analyses across similar projects
- Complex workflows with many dependencies
- Documentation generation tasks

**Goal**: Determine when workflows add value vs. when they're overhead compared to just chatting with Claude Code.

---

## Notes for Future Sessions

- All workflows and analyses are persistent in `.prose/`
- Remote analyses use GitHub API (no credentials needed for public repos)
- Output style is set to "Explanatory" for educational depth
- Consider generating analyses for all key projects in your workspace
- Use `explain-codebase.prose` as a template for custom analysis workflows
- Check OpenProse repository periodically for new features and updates
