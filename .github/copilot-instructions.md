# A2UI Copilot Instructions

## Project Overview

A2UI (Agent-to-User Interface) is an open-source protocol and renderer library enabling agents to generate declarative JSON-based UIs. The protocol separates UI structure from data, using an **adjacency list model** (flat component lists with ID references) rather than nested trees—optimized for LLM generation and streaming updates.

## Repository Structure

```
specification/      # JSON schemas (0.8 stable, 0.9 draft) defining protocol
renderers/
  lit/              # Core Lit-based web component renderer (@a2ui/lit)
  angular/          # Angular renderer (depends on @a2ui/lit)
samples/
  agent/adk/        # Python agent samples using Google ADK + A2A protocol
  client/           # Client apps (Angular, Lit shell)
a2a_agents/python/  # A2UI extension helpers for A2A SDK integration
tools/              # Editor and Inspector dev tools
docs/               # MkDocs documentation source
```

## Key Architecture Concepts

### Message Types (Server → Client)
- `surfaceUpdate`: Define/update components (adjacency list format)
- `dataModelUpdate`: Update application state at JSON Pointer paths
- `beginRendering`: Signal client to render with root component ID
- `deleteSurface`: Remove a UI surface

### Data Binding
Components bind to state via JSON Pointer paths (RFC 6901):
```json
{"text": {"path": "/user/name"}}     // bound to data
{"text": {"literalString": "Hello"}} // literal value
```

### Component Structure Pattern
Components use wrapper objects with type as key:
```json
{"id": "btn", "component": {"Button": {"child": "btn-text", "action": {...}}}}
```

## Development Workflows

### Running the Restaurant Demo (Full Stack)
```bash
# Terminal 1: Agent (requires GEMINI_API_KEY env var)
cd samples/agent/adk/restaurant_finder
uv run .

# Terminal 2: Lit renderer + shell client
cd renderers/lit && npm install && npm run build
cd ../../samples/client/lit/shell && npm install && npm run dev
```

### Angular Demo (Combined Command)
```bash
cd samples/client/angular
npm run demo:restaurant  # Runs agent + web client concurrently
```

### Building Renderers
```bash
# Lit renderer (core)
cd renderers/lit && npm run build

# Angular renderer (depends on Lit)
cd renderers/angular && npm run build
```

### Running Tests
```bash
# Lit tests
cd renderers/lit && npm test

# Angular tests
cd samples/client/angular && npm test
```

## Code Patterns

### Adding New UI Components (Lit)
1. Create component in [renderers/lit/src/0.8/ui/](renderers/lit/src/0.8/ui/) extending `Root`
2. Use `@customElement("a2ui-componentname")` decorator
3. Export from [renderers/lit/src/0.8/ui/ui.ts](renderers/lit/src/0.8/ui/ui.ts)
4. Add to tag name map for TypeScript support

### Adding Components (Angular)
Map to Lit components in [renderers/angular/src/lib/catalog/](renderers/angular/src/lib/catalog/) directory.

### Agent UI Generation (Python)
Agents generate A2UI JSON validated against schemas in `specification/0.8/json/`. See [samples/agent/adk/restaurant_finder/prompt_builder.py](samples/agent/adk/restaurant_finder/prompt_builder.py) for schema embedding in prompts.

### A2A Protocol Integration
Use helpers from `a2a_agents/python/a2ui_extension/`:
```python
from a2ui import create_a2ui_part, is_a2ui_part, A2UI_EXTENSION_URI
```

## Schema & Protocol Files

- **v0.8 (stable)**: [specification/0.8/json/server_to_client.json](specification/0.8/json/server_to_client.json)
- **Standard catalog**: [specification/0.8/json/standard_catalog_definition.json](specification/0.8/json/standard_catalog_definition.json)
- **v0.9 (draft)**: [specification/0.9/docs/a2ui_protocol.md](specification/0.9/docs/a2ui_protocol.md)

## Build System Notes

- **Wireit**: Used for task orchestration with dependency tracking (see `package.json` files)
- **Python**: Uses `uv` for package management, `hatch` for building
- **Monorepo linking**: `@a2ui/lit` is linked via `file:` references

## Security Considerations

Always treat agent-generated UI as untrusted input. Implement:
- Input sanitization for all component properties
- Content Security Policies (CSP)
- Strict sandboxing for any embedded content (iframes)
