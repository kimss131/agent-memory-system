# Agent Memory System

A persistent memory architecture for autonomous AI agents, inspired by production agent frameworks.

## Memory Layers
1. **Working Memory** — Current session context (volatile)
2. **Fact Store** — Durable facts with trust scoring and entity resolution
3. **Skills** — Reusable procedures with versioning
4. **Session History** — Searchable past conversations

## Features
- Entity resolution across fact entries
- Trust scoring with feedback loops
- Compositional queries (facts connected to multiple entities)
- Skill versioning and patch management
- Cross-session recall via keyword search

## Usage
```python
from agent_memory import MemorySystem

mem = MemorySystem(storage_path="./data")
mem.fact_store.add("User prefers concise responses", category="user_pref")
mem.skills.create("gas-optimization", content="...")

# Query
results = mem.fact_store.search("user preferences")
```

## License
MIT
