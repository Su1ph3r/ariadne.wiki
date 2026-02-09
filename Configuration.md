# Configuration

Ariadne looks for configuration in the following locations (in order):

1. Explicit `--config` path passed via CLI
2. `./config.yaml` or `./config.yml` (current directory)
3. `~/.ariadne/config.yaml` or `~/.ariadne/config.yml`
4. `~/.config/ariadne/config.yaml` (XDG standard)
5. `ARIADNE_*` environment variables
6. Built-in defaults

## Full Configuration Reference

```yaml
# config.yaml

llm:
  provider: anthropic        # LLM provider: anthropic, openai, ollama, lm_studio
  model: claude-sonnet-4-20250514
  api_key: ${ANTHROPIC_API_KEY}  # Environment variable substitution
  base_url: null             # Custom API base URL (for ollama, lm_studio, etc.)
  temperature: 0.7
  max_tokens: 4096
  timeout: 60                # Request timeout in seconds
  max_retries: 3             # Maximum retry attempts for transient failures
  retry_delay: 1.0           # Base delay for exponential backoff (seconds)

scoring:
  weights:
    cvss: 0.3
    exploit_available: 0.25
    network_position: 0.2
    privilege_required: 0.15
    detection_likelihood: 0.1
  min_path_score: 0.1        # Minimum score threshold for reported paths
  max_path_length: 10        # Maximum steps in a single attack path
  path_timeout_seconds: 30.0 # Timeout for path finding operations
  max_paths_per_query: 100   # Maximum paths to return per query

parsers:
  enabled:                   # Parsers to enable (empty = all)
    - nmap
    - nuclei
    - bloodhound
  custom_paths: []           # Additional directories to search for parser plugins
  auto_detect: true          # Automatically detect file types

output:
  default_format: html       # Default export format: html, json
  include_raw_findings: false
  max_paths: 20              # Maximum paths to include in reports
  template_dir: null         # Custom Jinja2 template directory

web:
  host: 127.0.0.1
  port: 8443
  debug: false
  cors_origins:
    - http://localhost:8443
  persistent_sessions: false  # Persist sessions across restarts (SQLite)
  session_ttl_hours: 24       # Session expiration time

playbook:
  enabled: false              # Enable playbook generation (or use --playbook flag)
  llm_enhance: true           # Use LLM to add OPSEC context and fill gaps
  include_detection_sigs: true  # Include detection signatures in playbook output
  max_fallbacks: 2            # Maximum fallback commands per playbook step

storage:
  data_dir: null              # Data directory (default: ~/.ariadne/data)
  session_db: null            # Session database path (default: ~/.ariadne/sessions.db)

mitre_techniques_path: null   # Path to custom MITRE ATT&CK techniques YAML
```

## Environment Variables

All config options can be set via environment variables with the `ARIADNE_` prefix. Nested keys use `__` as delimiter.

```bash
# LLM Configuration
export ARIADNE_LLM__PROVIDER=anthropic
export ARIADNE_LLM__API_KEY=sk-...
export ARIADNE_LLM__MODEL=claude-sonnet-4-20250514

# Web Configuration
export ARIADNE_WEB__PORT=9000
export ARIADNE_WEB__PERSISTENT_SESSIONS=true

# Playbook Configuration
export ARIADNE_PLAYBOOK__ENABLED=true
export ARIADNE_PLAYBOOK__LLM_ENHANCE=false

# Custom home directory
export ARIADNE_HOME=/opt/ariadne
```

## LLM Provider Examples

### Anthropic (default)

```yaml
llm:
  provider: anthropic
  model: claude-sonnet-4-20250514
  api_key: ${ANTHROPIC_API_KEY}
```

### OpenAI

```yaml
llm:
  provider: openai
  model: gpt-4o
  api_key: ${OPENAI_API_KEY}
```

### Ollama (local)

```yaml
llm:
  provider: ollama
  model: llama3
  base_url: http://localhost:11434
```

### LM Studio (local)

```yaml
llm:
  provider: lm_studio
  model: local-model
  base_url: http://localhost:1234/v1
```
