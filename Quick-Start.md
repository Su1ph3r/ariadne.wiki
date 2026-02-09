# Quick Start

## Command Line

```bash
# List available parsers
ariadne parsers list

# Validate scan data (dry run)
ariadne analyze ./scan_data/ --dry-run

# Full analysis with HTML report
ariadne analyze ./scan_data/ --output report --format html

# Export to JSON
ariadne analyze ./scan_data/ --output results --format json

# Generate operator playbooks alongside attack paths
ariadne analyze ./scan_data/ --output report --format html --playbook
```

## Web Interface

```bash
# Start the web server
ariadne web --port 8443

# Open browser to http://localhost:8443
```

## API Usage

```bash
# Upload files
curl -X POST http://localhost:8443/api/ingest/upload \
  -F "files=@nmap_scan.xml" \
  -F "files=@bloodhound_users.json"

# Build graph and analyze
curl -X POST http://localhost:8443/api/analysis/synthesize \
  -H "Content-Type: application/json" \
  -d '{"session_id": "YOUR_SESSION_ID"}'
```

## CLI Reference

### `ariadne analyze`

| Flag | Short | Description | Default |
|------|-------|-------------|---------|
| `INPUT_PATH` | | Path to recon data directory or file | (required) |
| `--output` | `-o` | Output file path | None |
| `--target` | `-t` | Crown jewel targets (repeatable) | None |
| `--llm` | | LLM provider/model (e.g., `ollama/llama3`) | Config default |
| `--config` | `-c` | Config file path | Auto-detected |
| `--playbook` | `-p` | Generate operator playbooks | `false` |
| `--dry-run` | | Validate inputs without full analysis | `false` |
| `--format` | `-f` | Output format: `json`, `html` | `html` |

### `ariadne web`

| Flag | Short | Description | Default |
|------|-------|-------------|---------|
| `--host` | `-h` | Host to bind | `127.0.0.1` |
| `--port` | `-p` | Port to bind | `8443` |
| `--reload` | | Enable auto-reload | `false` |
| `--config` | `-c` | Config file path | Auto-detected |

### `ariadne export`

| Flag | Short | Description | Default |
|------|-------|-------------|---------|
| `INPUT_PATH` | | Path to recon data | (required) |
| `--output` | `-o` | Output file | `graph_export` |
| `--format` | `-f` | Export format: `json`, `neo4j-cypher`, `graphml` | `json` |

### `ariadne parsers list`

Lists all available parsers with their file patterns and descriptions.

### `ariadne parsers info <name>`

Shows detailed information about a specific parser.
