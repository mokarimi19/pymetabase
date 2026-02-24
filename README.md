<p align="center">
  <h1 align="center">PyMetabase</h1>
  <p align="center">
    <strong>The most complete Python API wrapper and CLI for Metabase</strong>
  </p>
  <p align="center">
    <a href="https://pypi.org/project/pymetabase/"><img alt="PyPI" src="https://img.shields.io/pypi/v/pymetabase?color=blue&label=PyPI"></a>
    <a href="https://pypi.org/project/pymetabase/"><img alt="Python" src="https://img.shields.io/pypi/pyversions/pymetabase"></a>
    <a href="https://github.com/mokarimi19/pymetabase/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/mokarimi19/pymetabase"></a>
    <a href="https://github.com/mokarimi19/pymetabase/actions"><img alt="Tests" src="https://img.shields.io/badge/tests-190%20passed-brightgreen"></a>
    <a href="https://pypi.org/project/pymetabase/"><img alt="Downloads" src="https://img.shields.io/pypi/dm/pymetabase?color=orange"></a>
  </p>
</p>

---

Export millions of rows, manage cards, dashboards, collections, execute parameterized queries, and access every Metabase API endpoint -- from Python or the command line.

## Why PyMetabase?

| Feature | PyMetabase | Other Libraries |
|---------|:----------:|:---------------:|
| Full Metabase API coverage | Yes | Partial |
| CLI tool | Yes | No |
| Automatic chunking for large exports | Yes | No |
| Parameterized queries (`{{param}}`) | Yes | No |
| Session token persistence & reuse | Yes | No |
| Resume interrupted exports | Yes | No |
| rclone-style remote management | Yes | No |
| Cards, Dashboards, Collections API | Yes | Rare |
| Generic API access (any endpoint) | Yes | Rare |
| Search, Users, Tables/Fields API | Yes | No |

## Installation

```bash
pip install pymetabase
```

## Quick Start

### Python

```python
from pymetabase import Metabase

with Metabase(url="https://metabase.example.com", username="user@example.com", password="pass") as mb:
    # Export query results (auto-chunks large datasets)
    result = mb.export(database="Analytics", query="SELECT * FROM users", output="users.jsonl")
    print(f"Exported {result.total_rows:,} rows in {result.duration_seconds:.1f}s")
```

### CLI

```bash
# Configure your server once
pymetabase config

# Export data
pymetabase export -d Analytics -q "SELECT * FROM users" -o users.jsonl

# List resources
pymetabase cards
pymetabase dashboards
pymetabase collections

# Search across everything
pymetabase search "revenue"

# Execute any query with parameters
pymetabase query -d Analytics -q "SELECT * FROM orders WHERE status = {{status}}" -p status=completed
```

## Features

### Generic API Access

Access **any** Metabase API endpoint directly:

```python
with Metabase(url=url, username=user, password=pwd) as mb:
    # GET, POST, PUT, DELETE -- any endpoint
    mb.get("/api/card")
    mb.post("/api/card", json={"name": "My Question", ...})
    mb.put("/api/card/1", json={"name": "Updated"})
    mb.delete_resource("/api/card/1")
```

```bash
# From the CLI
pymetabase api get /api/card
pymetabase api post /api/card --json-body '{"name": "New Card", ...}'
```

### Cards / Saved Questions

```python
cards = mb.list_cards()
card = mb.get_card(42)
result = mb.execute_card(42, parameters={"date": "2024-01-01"})

new_card = mb.create_card(
    name="Monthly Revenue",
    dataset_query={"database": 1, "type": "native", "native": {"query": "SELECT ..."}},
    collection_id=5,
)
mb.update_card(42, name="Updated Name")
mb.delete_card(42)
```

### Dashboards

```python
dashboards = mb.list_dashboards()
dash = mb.get_dashboard(1)

mb.create_dashboard("Q4 Report", collection_id=3, description="Quarterly metrics")
mb.update_dashboard(1, name="Q4 Report - Final")
mb.delete_dashboard(1)
```

### Collections

```python
collections = mb.list_collections()
items = mb.get_collection_items("root")  # or collection ID
mb.create_collection("Data Team", parent_id=1, color="#509EE3")
```

### Search

```python
results = mb.search("revenue", models=["card", "dashboard"])
```

### Users

```python
me = mb.get_current_user()
user = mb.get_user(1)
users = mb.list_users()  # admin only
```

### Tables & Fields

```python
tables = mb.list_tables("Analytics")
table = mb.get_table(1)
metadata = mb.get_table_metadata(1)
field = mb.get_field(42)
values = mb.get_field_values(42)
```

### Parameterized Queries

Use `{{param}}` syntax in SQL, pass values as a dict:

```python
with mb:
    # Python API
    result = mb.query(
        "SELECT * FROM orders WHERE total > {{min_total}} AND status = {{status}}",
        database="Analytics",
        parameters={"min_total": 1000, "status": "completed"},
    )

    # Export with parameters
    mb.export(
        database="Analytics",
        query="SELECT * FROM users WHERE created_at > {{since}}",
        output="new_users.jsonl",
        parameters={"since": "2024-01-01"},
    )
```

```bash
# CLI
pymetabase query -d Analytics \
    -q "SELECT * FROM orders WHERE total > {{min_total}}" \
    -p min_total=1000

pymetabase export -d Analytics \
    -q "SELECT * FROM users WHERE role = {{role}}" \
    -o admins.jsonl -p role=admin
```

### Large Dataset Export

Automatic chunking with ROW_NUMBER() for datasets with millions of rows:

```python
with mb:
    result = mb.export(
        database="Analytics",
        query="SELECT * FROM events",  # 10M+ rows
        output="events.jsonl",
        chunk_size=500000,              # 500K rows per chunk
        checkpoint_file="progress.json", # resume if interrupted
        progress_callback=lambda cur, total, rate: print(f"{cur:,}/{total:,} ({rate:.0f}/s)"),
    )
```

**How it works:**
- Counts total rows first
- Splits into chunks using `ROW_NUMBER() OVER ()`
- Retries failed chunks with exponential backoff
- Saves progress to checkpoint file for resume
- Works with any SQL (CTEs, JOINs, subqueries)

### Export Formats

```bash
pymetabase export -d DB -q "SELECT 1" -o data.jsonl  # JSON Lines (default)
pymetabase export -d DB -q "SELECT 1" -o data.json   # JSON array
pymetabase export -d DB -q "SELECT 1" -o data.csv    # CSV
```

### Table Export with Filtering

```python
with mb:
    mb.export_table(
        database="Analytics",
        table="users",
        output="active_users.csv",
        columns=["id", "name", "email"],
        where="active = true",
        order_by="created_at DESC",
        limit=10000,
    )
```

## Remote Management

Manage multiple Metabase servers like rclone manages cloud storage:

```bash
# Add a remote
pymetabase config

# List remotes
pymetabase listremotes
# Configured remotes (2):
#   - production (default): https://metabase.example.com
#   - staging: https://staging.metabase.example.com

# Use a specific remote
pymetabase -r staging export -d DB -q "SELECT 1" -o out.jsonl

# Test connection
pymetabase testremote production

# Show details
pymetabase showremote production

# Who am I?
pymetabase whoami
```

**Session tokens are persisted** -- PyMetabase reuses tokens across runs, so you don't re-authenticate every time.

Config is stored at:
- **macOS/Linux:** `~/.config/pymetabase/config.json`
- **Windows:** `%APPDATA%\pymetabase\config.json`

## Configuration

PyMetabase supports multiple configuration methods (highest priority first):

### 1. Direct Parameters

```python
mb = Metabase(url="https://...", username="...", password="...")
```

### 2. Remote (recommended)

```bash
pymetabase config  # interactive setup
pymetabase -r myserver export ...
```

### 3. Credentials File

```json
[{"SERVER_NAME": "https://...", "USERNAME": "...", "PASSWORD": "..."}]
```

```python
mb = Metabase(credentials_file="credentials.json")
```

### 4. Config File (YAML)

```yaml
metabase:
  url: https://metabase.example.com
  username: user@example.com
  password: password

defaults:
  chunk_size: 500000
  format: jsonl

retry:
  max_retries: 3
  delay: 1.0
  timeout: 600
```

### 5. Environment Variables

```bash
export METABASE_URL=https://metabase.example.com
export METABASE_USERNAME=user@example.com
export METABASE_PASSWORD=password
```

## CLI Reference

| Command | Description |
|---------|-------------|
| `export` | Export SQL query results to file |
| `export-table` | Export a table with optional filtering |
| `query` | Execute SQL and print results |
| `cards` | List saved questions |
| `card <id>` | Show card details |
| `execute-card <id>` | Run a saved question |
| `dashboards` | List dashboards |
| `dashboard <id>` | Show dashboard with cards |
| `collections` | List collections |
| `collection <id>` | Show collection items |
| `search <query>` | Search across all resources |
| `users` | List users (admin) |
| `whoami` | Show current user |
| `list-databases` | List databases |
| `list-tables` | List tables in a database |
| `api <method> <endpoint>` | Raw API request |
| `config` | Add/edit/delete remotes |
| `listremotes` | List configured remotes |
| `selectremote` | Set default remote |
| `showremote <name>` | Show remote config |
| `deleteremote <name>` | Delete a remote |
| `testremote [name]` | Test connection |

## Python API Reference

### Metabase Client

```python
Metabase(
    url: str = None,
    username: str = None,
    password: str = None,
    config_file: str = None,
    credentials_file: str = None,
    remote_name: str = None,    # for token persistence
    persist_token: bool = True,  # reuse sessions across runs
)
```

### Methods

**Generic API:**
`get(endpoint)` `post(endpoint)` `put(endpoint)` `delete_resource(endpoint)`

**Cards:**
`list_cards()` `get_card(id)` `create_card(...)` `update_card(id)` `delete_card(id)` `execute_card(id, parameters)`

**Dashboards:**
`list_dashboards()` `get_dashboard(id)` `create_dashboard(...)` `update_dashboard(id)` `delete_dashboard(id)`

**Collections:**
`list_collections()` `get_collection(id)` `get_collection_items(id)` `create_collection(...)`

**Search:** `search(query, models, limit)`

**Users:** `get_current_user()` `list_users()` `get_user(id)`

**Tables/Fields:** `list_tables(db)` `get_table(id)` `get_table_metadata(id)` `get_field(id)` `get_field_values(id)`

**Queries:** `query(sql, database, parameters)`

**Export:** `export(query, output, database, parameters, chunk_size, ...)` `export_table(table, output, ...)`

**Connection:** `connect()` `disconnect()`

### ExportResult

```python
ExportResult.total_rows         # int
ExportResult.chunks             # int
ExportResult.duration_seconds   # float
ExportResult.output_file        # str
ExportResult.rate_per_second    # float
ExportResult.format             # str
```

## Requirements

- Python 3.9+
- requests, sqlglot, pyyaml

**Optional:**
```bash
pip install pymetabase[excel]    # pandas + openpyxl
pip install pymetabase[parquet]  # pyarrow
```

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

```bash
git clone https://github.com/mokarimi19/pymetabase.git
cd pymetabase
pip install -e ".[dev]"
pytest
```

## License

[MIT](LICENSE)
