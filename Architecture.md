# Architecture

## Data Flow

```
Input Files --> Parsers --> Entities --> Graph Builder --> NetworkX Graph
                                                              |
                                                              v
                                                         Path Finding
                                                              |
                                                              v
                                                      LLM Enrichment
                                                              |
                                                              v
                                                          Scoring
                                                              |
                                              +---------------+---------------+
                                              |                               |
                                              v                               v
                                     Playbook Generator              HTML/JSON Report
                                    (template + LLM)                 (with playbooks)
```

## Core Components

### Parsers (`ariadne.parsers`)

Plugin-based system that normalizes tool output into unified entity models. Each parser:
- Registers via `@register_parser` decorator
- Declares `file_patterns` for auto-detection
- Implements `parse()` yielding entity objects
- Optionally implements `can_parse()` for content sniffing

Currently supports 45+ security tools across network scanning, AD enumeration, AD attacks, C2 frameworks, post-exploitation, reconnaissance, and cloud.

### Models (`ariadne.models`)

Pydantic data models for the entire domain:

| Module | Models | Purpose |
|--------|--------|---------|
| `asset.py` | `Host`, `Service`, `User`, `Group`, `Domain`, `CloudResource` | Assets discovered in the environment |
| `finding.py` | `Vulnerability`, `Credential`, `Misconfiguration` | Security findings |
| `relationship.py` | `Relationship`, `RelationType` | Directed edges between entities |
| `attack_path.py` | `AttackPath`, `AttackStep`, `AttackTechnique` | Synthesized attack paths |
| `playbook.py` | `Playbook`, `PlaybookStep`, `PlaybookCommand` | Operator playbooks |

### Graph (`ariadne.graph`)

NetworkX-based knowledge graph:

- **`GraphStore`** -- Manages the graph lifecycle (build, query, export)
- **`GraphBuilder`** -- Constructs the graph from parsed entities and relationships
- **`queries.py`** -- Path finding algorithms, attack subgraph extraction, centrality analysis

### Engine (`ariadne.engine`)

Orchestration layer:

- **`Synthesizer`** -- Main orchestrator: parse → build graph → find paths → score → generate playbooks → export
- **`PlaybookGenerator`** -- Converts attack paths into operator playbooks using templates + LLM
- **`scoring.py`** -- Probability-based scoring with configurable weights
- **`techniques.py`** -- MITRE ATT&CK technique mapper

### LLM (`ariadne.llm`)

- **`LLMClient`** -- LiteLLM wrapper with retry logic, rate limiting, and multiple provider support
- **`prompts.py`** -- Prompt templates for path analysis, OPSEC enhancement, and playbook step generation

### Output (`ariadne.output`)

- **`HtmlReporter`** -- Generates HTML reports with Jinja2 templates and fallback HTML generation
- **`JsonReporter`** -- Generates structured JSON reports
- Both support optional playbook sections embedded per attack path

### Web (`ariadne.web`)

- **FastAPI application** with REST API endpoints
- **Session management** with memory and SQLite backends
- **Dashboard** for interactive upload and visualization

## Relationship Types

Ariadne models 28 relationship types between entities. Of these, 20 are classified as "attack relationships" used for path finding:

| Category | Relationships |
|----------|--------------|
| **Network Access** | `CAN_REACH`, `HAS_ACCESS`, `CAN_SSH`, `CAN_RDP`, `CAN_PSREMOTE`, `ADMIN_TO` |
| **Exploitation** | `CAN_EXPLOIT` |
| **Sessions** | `HAS_SESSION` |
| **AD ACL Abuse** | `HAS_GENERIC_ALL`, `HAS_GENERIC_WRITE`, `HAS_WRITE_OWNER`, `HAS_WRITE_DACL`, `CAN_ADD_MEMBER`, `CAN_FORCE_CHANGE_PASSWORD`, `CAN_READ_LAPS`, `CAN_READ_GMSA`, `OWNS` |
| **Cloud** | `CAN_ASSUME` |

Non-attack relationships (`RUNS_ON`, `MEMBER_OF`, `HAS_VULNERABILITY`, `CONTAINS`, `RESOLVES_TO`, etc.) provide structural context but are not traversed during path finding.
