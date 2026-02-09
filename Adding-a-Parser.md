# Adding a Parser

## Overview

Parsers normalize tool output into Ariadne's unified entity models. Each parser is a Python class that inherits from `BaseParser` and registers itself via the `@register_parser` decorator.

## Step 1: Create the Parser File

Create a new file in `src/ariadne/parsers/`:

```python
# src/ariadne/parsers/mytool.py

import json
from pathlib import Path
from typing import Generator

from ariadne.parsers.base import BaseParser, Entity
from ariadne.parsers.registry import register_parser
from ariadne.models.asset import Host, Service
from ariadne.models.finding import Vulnerability
from ariadne.models.relationship import Relationship, RelationType


@register_parser
class MyToolParser(BaseParser):
    name = "mytool"
    description = "Parse MyTool output"
    file_patterns = ["*.mytool.json", "*mytool*.json"]
    entity_types = ["Host", "Service", "Vulnerability"]

    def parse(self, file_path: Path) -> Generator[Entity, None, None]:
        """Parse a MyTool output file and yield entities."""
        data = json.loads(file_path.read_text())

        for item in data:
            host = Host(
                ip=item["ip"],
                hostname=item.get("hostname"),
            )
            yield host

            for port_info in item.get("ports", []):
                service = Service(
                    host_id=host.id,
                    port=port_info["port"],
                    protocol=port_info.get("protocol", "tcp"),
                    name=port_info.get("service_name"),
                )
                yield service

                # Create relationship: host RUNS_ON service
                yield Relationship(
                    source_id=service.id,
                    target_id=host.id,
                    relation_type=RelationType.RUNS_ON,
                )

    @classmethod
    def can_parse(cls, file_path: Path) -> bool:
        """Content sniffing for ambiguous file types."""
        if file_path.suffix != ".json":
            return False
        try:
            content = file_path.read_bytes()[:1000]
            return b'"mytool"' in content.lower()
        except Exception:
            return False
```

## Step 2: Register the Parser

Import the parser in `src/ariadne/parsers/registry.py` so it gets registered on module load:

```python
# In the imports section of registry.py
from ariadne.parsers.mytool import MyToolParser  # noqa: F401
```

## Step 3: Write Tests

Create `tests/test_parsers/test_mytool.py`:

```python
import json
from pathlib import Path

import pytest

from ariadne.parsers.mytool import MyToolParser
from ariadne.models.asset import Host, Service


class TestMyToolParser:
    def test_name(self):
        parser = MyToolParser()
        assert parser.name == "mytool"

    def test_can_parse_valid_file(self, tmp_path):
        f = tmp_path / "scan.mytool.json"
        f.write_text(json.dumps([{"ip": "10.0.0.1", "mytool": True}]))
        assert MyToolParser.can_parse(f)

    def test_can_parse_rejects_non_json(self, tmp_path):
        f = tmp_path / "scan.xml"
        f.write_text("<xml/>")
        assert not MyToolParser.can_parse(f)

    def test_parse_hosts(self, tmp_path):
        f = tmp_path / "scan.mytool.json"
        f.write_text(json.dumps([
            {"ip": "10.0.0.1", "hostname": "web01"},
            {"ip": "10.0.0.2", "hostname": "db01"},
        ]))

        parser = MyToolParser()
        entities = list(parser.parse(f))

        hosts = [e for e in entities if isinstance(e, Host)]
        assert len(hosts) == 2
        assert hosts[0].ip == "10.0.0.1"
        assert hosts[1].hostname == "db01"

    def test_parse_services(self, tmp_path):
        f = tmp_path / "scan.mytool.json"
        f.write_text(json.dumps([{
            "ip": "10.0.0.1",
            "ports": [
                {"port": 80, "service_name": "http"},
                {"port": 443, "service_name": "https"},
            ],
        }]))

        parser = MyToolParser()
        entities = list(parser.parse(f))

        services = [e for e in entities if isinstance(e, Service)]
        assert len(services) == 2
```

## Step 4: Verify

```bash
# Run your tests
pytest tests/test_parsers/test_mytool.py -v

# Verify the parser appears in the list
ariadne parsers list

# Test with real data
ariadne analyze ./my_scan_data/ --dry-run
```

## Parser Guidelines

- **Yield entities as you go** -- use generators, don't build large lists in memory
- **Handle missing data gracefully** -- use `.get()` with defaults, don't crash on partial output
- **Create relationships** -- yield `Relationship` objects to connect entities in the graph
- **Content sniffing** -- implement `can_parse()` for file types shared by multiple tools (e.g., generic `.json`)
- **File patterns** -- be specific enough to avoid false matches but flexible enough to handle common naming variations
