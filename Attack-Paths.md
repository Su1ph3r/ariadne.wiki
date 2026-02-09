# Attack Paths

## Overview

An **attack path** is an ordered sequence of steps that an adversary could take to move from an initial foothold to a high-value target. Each step represents traversing a relationship edge in the knowledge graph -- exploiting a vulnerability, abusing an ACL permission, pivoting via RDP, assuming a cloud role, etc.

## How Paths Are Discovered

1. **Graph Construction** -- Parsed entities (hosts, users, services, credentials, vulnerabilities) are added to a NetworkX directed graph with typed edges representing relationships.

2. **Attack Subgraph Extraction** -- Only edges with `ATTACK_RELATIONSHIPS` types are considered for path finding. Structural edges like `RUNS_ON` and `MEMBER_OF` are excluded.

3. **Path Finding** -- Ariadne uses shortest-path and all-simple-paths algorithms to find routes from source nodes (initial access points) to target nodes (crown jewels). Path finding has configurable timeout and max path limits to prevent runaway enumeration.

4. **LLM Enrichment** -- When an LLM provider is configured, discovered paths are analyzed for realism, feasibility, and narrative context.

5. **Scoring** -- Each path receives a probability score based on configurable weights.

## Scoring Model

| Factor | Default Weight | Description |
|--------|---------------|-------------|
| CVSS Score | 0.30 | Base CVSS score of vulnerabilities along the path |
| Exploit Availability | 0.25 | Whether public exploits or Metasploit modules exist |
| Network Position | 0.20 | Reachability and network segmentation |
| Privilege Required | 0.15 | Authentication and privilege requirements |
| Detection Likelihood | 0.10 | How likely the activity is to be detected |

Paths scoring below `min_path_score` (default: 0.1) are filtered out. Paths are capped at `max_path_length` steps (default: 10).

## Attack Path Model

```
AttackPath
├── id: str
├── name: str
├── description: str
├── probability: float (0.0 - 1.0)
├── steps: list[AttackStep]
│   ├── order: int
│   ├── action: str (e.g., "Has Generic All")
│   ├── description: str
│   ├── source_asset_id: str
│   ├── target_asset_id: str
│   ├── technique: AttackTechnique | None
│   │   ├── technique_id: str (e.g., "T1003.006")
│   │   ├── name: str
│   │   └── tactic: str
│   └── finding_ids: list[str]
└── llm_analysis: str | None
```

## MITRE ATT&CK Mapping

Each attack step is automatically mapped to MITRE ATT&CK techniques via the `TechniqueMapper`. Mappings can be customized by providing an external YAML file via `mitre_techniques_path` in config.

## Crown Jewel Targeting

Use the `--target` flag to specify high-value targets:

```bash
ariadne analyze ./scan_data/ --target DC01 --target "Domain Admins" --output report
```

Ariadne will prioritize paths leading to these targets and highlight them in reports.
