# sibyl-memory-langgraph

LangGraph [BaseStore](https://langchain-ai.github.io/langgraph/concepts/persistence/#store) integration backed by [Sibyl Memory](https://github.com/Sibyl-Labs/Sibyl-Memory)'s local SQLite + FTS5 engine.

## What this gives you

- **Persistent cross-thread memory** — agents remember across conversations
- **Full-text search** — FTS5-powered search without vector embeddings
- **Zero infrastructure** — no Pinecone, no Weaviate, just SQLite
- **Automatic cap management** — free-tier 2 MB, paid uncapped

## Quick Start

### 1. Install Sibyl Memory + this package

```bash
pip install sibyl-memory-client sibyl-memory-langgraph
```

### 2. Activate Sibyl Memory

```bash
sibyl init
```

This opens a browser for email-based activation. Free tier gets 2 MB storage.

### 3. Use in your LangGraph project

```python
from sibyl_memory_langgraph import SibylStore
from langgraph.graph import StateGraph, MessagesState

# Create the store
store = SibylStore()

# Use as LangGraph's store parameter
graph = StateGraph(MessagesState, store=store)
# ... build your graph as usual ...
```

### 4. Store and retrieve memories

```python
from sibyl_memory_langgraph import SibylStore

store = SibylStore()

# Store a value (namespace, key, value)
store.put(("user", "123"), "name", {"value": "Alice"})
store.put(("user", "123"), "preferences", {"theme": "dark", "language": "en"})

# Retrieve it
item = store.get(("user", "123"), "name")
print(item.value)  # {"value": "Alice"}

# Search across a namespace
items = store.search(("user",), query="Alice")

# Delete
store.delete(("user", "123"), "name")
```

### 5. Batch operations (for LangGraph's internal use)

```python
from langgraph.store.base import GetOp, PutOp

results = store.batch([
    PutOp(namespace=("user", "1"), key="name", value={"value": "Alice"}),
    PutOp(namespace=("user", "2"), key="name", value={"value": "Bob"}),
    GetOp(namespace=("user", "1"), key="name"),
])
```

## How it works

LangGraph's `(namespace, key, value)` model maps to Sibyl Memory's `(category, name, body)`:

| LangGraph | Sibyl Memory |
|-----------|--------------|
| `namespace` tuple | `category` string (joined with "/") |
| `key` | `name` |
| `value` dict | `body` (JSON) |

Search queries are powered by FTS5 full-text search, giving you fast keyword matching without vector embeddings.

## Custom configuration

```python
store = SibylStore(
    db_path="/path/to/custom/memory.db",  # default: ~/.sibyl-memory/memory.db
    tenant_id="my-agent",                   # default: "langgraph"
)
```

## Running the tests

```bash
pip install pytest
pytest tests/ -v
```

## License

MIT
