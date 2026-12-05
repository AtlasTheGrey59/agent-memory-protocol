# Agent Memory Protocol

Minimal, open protocol for persistent memory in LLM agents.

Agents append a structured memory block at the end of every response. Downstream systems extract it without extra model calls. Token savings of 85-95% on long conversations are typical.

## Why it exists

Long-running agents lose context. This protocol gives them a compact, self-describing memory that survives compaction and can be shared across tools.

## Format

```json
{
  "memory": {
    "facts": ["user prefers concise output"],
    "decisions": ["use MIT license"],
    "open_tasks": ["add schema validation"]
  }
}
```

## Status

Public, MIT-licensed, actively maintained. Intended as lightweight infrastructure other agent frameworks can depend on.

## License

MIT
