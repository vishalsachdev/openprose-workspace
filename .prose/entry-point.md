# Entry Point Analysis

## Main Entry Point

**File**: `.prose/state.json`  
**Type**: Workflow State Registry  
**Role**: Bootstrap and Workflow Orchestration

### Initialization Sequence

```
1. OpenProse VM Boot
   ↓
2. Check .prose/state.json for configuration
   ├─ Read telemetry preferences
   ├─ Load registered workflows
   └─ Check initialization status
   ↓
3. Load Plugin Configuration
   └─ .claude/settings.local.json
      └─ open-prose@prose plugin enabled
   ↓
4. Workflow Selection
   ├─ Available workflows from state
   └─ Ready for execution
   ↓
5. Execution Environment
   └─ OpenProse VM initialized
```

### Key Configuration Points

**Plugin System** (`.claude/settings.local.json`)
```json
{
  "enabledPlugins": {
    "open-prose@prose": true
  }
}
```

**Workflow Registry** (`.prose/state.json`)
```json
{
  "initialized": true,
  "telemetry": false,
  "workflows": [
    {
      "name": "explain-codebase",
      "status": "ready"
    }
  ]
}
```

## Program Flow

1. **Startup**: OpenProse VM loads configuration
2. **Detection**: Scans for `.prose/state.json`
3. **Loading**: Reads workflow registry and settings
4. **Selection**: User chooses workflow or creates new
5. **Execution**: Runs selected workflow steps

## Telemetry & Preferences

- **Telemetry**: Disabled
- **First-Time Setup**: Completed
- **Ready State**: All systems initialized

