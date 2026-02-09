# Ariadne Wiki

**AI-Powered Attack Path Synthesizer for Penetration Testing and Red Team Operations**

Ariadne ingests output from security tools, builds a knowledge graph of discovered assets and relationships, and uses AI to synthesize realistic attack paths with MITRE ATT&CK technique mappings. It then generates executable operator playbooks to turn those paths into action.

Named after the mythological princess who provided Theseus with the thread to navigate the Labyrinth, Ariadne helps security professionals navigate complex environments by illuminating paths from initial access to high-value targets.

---

## Quick Navigation

### Getting Started
- [[Installation]] -- Prerequisites, source install, Docker
- [[Quick Start]] -- First analysis in 5 minutes
- [[Configuration]] -- YAML config, environment variables, all options

### Core Concepts
- [[Architecture]] -- System design, data flow, component overview
- [[Supported Tools]] -- All 45+ parsers and their output formats
- [[Attack Paths]] -- How paths are discovered and scored

### Operator Playbooks
- [[Playbook Overview]] -- What playbooks are and how they work
- [[Playbook Templates]] -- Template database and coverage
- [[Playbook Configuration]] -- Tuning playbook generation

### Development
- [[Adding a Parser]] -- Step-by-step guide for new tool parsers
- [[Running Tests]] -- Test suite, coverage, linting
- [[API Reference]] -- REST API endpoints and usage

---

## Disclaimer

This tool is intended for authorized security testing only. Always obtain proper authorization before conducting security assessments.
