# API Reference

The Ariadne web server exposes a REST API. Full interactive documentation is available at `/docs` when running the server.

## Starting the Server

```bash
ariadne web --port 8443
# API docs at http://localhost:8443/docs
```

## Endpoints

### Ingestion

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/ingest/upload` | Upload scan files |
| `GET` | `/api/ingest/session/{id}` | Get session info |
| `DELETE` | `/api/ingest/session/{id}` | Delete session |
| `GET` | `/api/ingest/parsers` | List available parsers |

### Graph

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/graph/build` | Build knowledge graph from ingested data |
| `GET` | `/api/graph/{session}/stats` | Get graph statistics (node/edge counts) |
| `GET` | `/api/graph/{session}/nodes` | Get graph nodes |
| `GET` | `/api/graph/{session}/edges` | Get graph edges |
| `GET` | `/api/graph/{session}/visualization` | Get Cytoscape.js format (paginated) |

### Analysis

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/analysis/synthesize` | Generate attack paths |
| `GET` | `/api/analysis/{session}/paths` | Get discovered paths |
| `GET` | `/api/analysis/{session}/export` | Export results |

## Example Workflow

### 1. Upload Files

```bash
curl -X POST http://localhost:8443/api/ingest/upload \
  -F "files=@nmap_scan.xml" \
  -F "files=@bloodhound_users.json" \
  -F "files=@crackmapexec_output.json"
```

Response:
```json
{
  "session_id": "abc123",
  "files_accepted": 3,
  "parsers_matched": ["nmap", "bloodhound", "crackmapexec"]
}
```

### 2. Build Graph and Analyze

```bash
curl -X POST http://localhost:8443/api/analysis/synthesize \
  -H "Content-Type: application/json" \
  -d '{"session_id": "abc123"}'
```

### 3. Get Results

```bash
# Get attack paths
curl http://localhost:8443/api/analysis/abc123/paths

# Export as HTML
curl http://localhost:8443/api/analysis/abc123/export?format=html -o report.html

# Export as JSON
curl http://localhost:8443/api/analysis/abc123/export?format=json -o results.json
```

### 4. Visualize Graph

```bash
# Get first page of graph data (Cytoscape.js format)
curl "http://localhost:8443/api/graph/abc123/visualization?limit=500"

# Filter by node type
curl "http://localhost:8443/api/graph/abc123/visualization?node_type=host&limit=100"

# Paginate
curl "http://localhost:8443/api/graph/abc123/visualization?offset=500&limit=500"
```

## Pagination

The `/visualization` endpoint supports server-side pagination:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `offset` | int | 0 | Number of nodes to skip |
| `limit` | int | 500 | Maximum nodes to return |
| `node_type` | string | (all) | Filter by node type |

Response includes pagination metadata:

```json
{
  "elements": { "nodes": [...], "edges": [...] },
  "pagination": {
    "offset": 0,
    "limit": 500,
    "total_nodes": 1234,
    "total_edges": 5678,
    "returned_nodes": 500,
    "returned_edges": 234,
    "has_more": true
  }
}
```
