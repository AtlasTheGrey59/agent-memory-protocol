# Agent Memory Protocol

Minimal open protocol for persistent memory in LLM agents.

An agent appends one structured memory block at the end of every response. The next turn re-injects that block instead of the full transcript. No second model call is required to extract it.

## Format

```json
{
  "memory": {
    "facts": ["user prefers concise output"],
    "decisions": ["use MIT license"],
    "open_tasks": ["validate against schema.json"],
    "context": "one sentence on the current focus"
  }
}
```

Normative schema: [schema.json](schema.json). Worked example: [examples/turn.json](examples/turn.json).

## Companion repositories

- Extractor: https://github.com/AtlasTheGrey59/agent-memory-cli
- Spec notes: https://github.com/AtlasTheGrey59/grok-memory-protocol
- Prompt templates: https://github.com/AtlasTheGrey59/prompt-forge-templates

## License

MIT
