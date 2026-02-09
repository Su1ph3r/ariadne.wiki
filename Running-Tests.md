# Running Tests

## Test Suite

```bash
# Run all tests
pytest

# Run with verbose output
pytest -v

# Run with coverage
pytest --cov=ariadne --cov-report=html

# Run specific test file
pytest tests/test_parsers/test_nmap.py -v

# Run specific test class
pytest tests/test_engine/test_playbook.py::TestTemplateLookup -v

# Run single test
pytest tests/test_parsers/test_nmap.py::TestNmapParser::test_parse_simple_host -v
```

## Test Organization

```
tests/
├── conftest.py                    # Shared fixtures (config, models, sample data)
├── test_models/                   # Pydantic model tests
├── test_parsers/                  # Parser tests (one file per parser)
│   ├── test_nmap.py
│   ├── test_bloodhound.py
│   └── ...
├── test_engine/                   # Engine tests
│   ├── test_playbook.py           # PlaybookGenerator tests (46 tests)
│   └── ...
├── test_graph/                    # Graph store and query tests
├── test_llm/                      # LLM client tests
├── test_web/                      # Web app and session store tests
└── test_output/                   # Report generator tests
```

## Code Quality

```bash
# Lint
ruff check src/

# Format
ruff format src/

# Type check
mypy src/ariadne/
```

## Key Test Areas

### Playbook Tests (`test_engine/test_playbook.py`)

46 tests across 7 test classes:

| Class | Tests | What It Covers |
|-------|-------|----------------|
| `TestSafeFormatDict` | 3 | Placeholder rendering with missing keys |
| `TestTemplateLookup` | 6 | Template resolution with technique-specific and generic fallback |
| `TestRelationTypeResolution` | 4 | Action string → RelationType reversal |
| `TestEntityContextResolution` | 5 | Building placeholder context from graph entities |
| `TestStepGeneration` | 10 | Template-based, LLM-based, and manual fallback step generation |
| `TestPlaybookGeneration` | 15 | Full playbook lifecycle with/without LLM, complexity, timing |
| `TestMaxFallbacks` | 3 | Fallback command limit enforcement |

### Fixtures

Common fixtures in `tests/conftest.py`:

- `sample_config` -- Default `AriadneConfig` instance
- `sample_host`, `sample_service`, `sample_vulnerability`, etc. -- Sample entity instances
- `sample_attack_path` -- Multi-step attack path for testing
- `sample_playbook_command`, `sample_playbook_step`, `sample_playbook` -- Playbook model instances
