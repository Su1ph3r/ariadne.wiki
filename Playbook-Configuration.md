# Playbook Configuration

## Config Options

```yaml
playbook:
  enabled: false              # Enable playbook generation
  llm_enhance: true           # Use LLM to add OPSEC context and fill gaps
  include_detection_sigs: true  # Include detection signatures in output
  max_fallbacks: 2            # Maximum fallback commands per step
```

## Options Explained

### `enabled`

**Default:** `false`

Controls whether playbook generation runs during analysis. Can also be enabled per-invocation with the `--playbook` / `-p` CLI flag, which overrides this setting.

```bash
# Config-based
# Set playbook.enabled: true in config.yaml

# CLI-based (overrides config)
ariadne analyze ./scan_data/ --output report --playbook
```

### `llm_enhance`

**Default:** `true`

When enabled and an LLM provider is configured, playbooks receive two enhancements:

1. **Gap filling** -- Attack steps with no matching template get LLM-generated commands instead of a manual placeholder
2. **OPSEC enrichment** -- After template generation, the full playbook is sent to the LLM for contextual OPSEC notes and additional detection signatures

Set to `false` to use templates only (faster, no API costs, fully deterministic).

### `include_detection_sigs`

**Default:** `true`

Controls whether detection signatures are included in the playbook output. Detection signatures describe indicators that defenders might use to detect each step (e.g., Windows Event IDs, Sigma rules, network signatures).

Set to `false` if you want cleaner output focused only on execution commands.

### `max_fallbacks`

**Default:** `2`

Maximum number of fallback commands to include per playbook step. Templates may define more fallbacks than this limit; only the first N are included.

Set to `0` to disable fallback commands entirely. Set higher if you want more alternative techniques per step.

## Environment Variables

```bash
export ARIADNE_PLAYBOOK__ENABLED=true
export ARIADNE_PLAYBOOK__LLM_ENHANCE=false
export ARIADNE_PLAYBOOK__INCLUDE_DETECTION_SIGS=true
export ARIADNE_PLAYBOOK__MAX_FALLBACKS=3
```

## Recipes

### Templates only (no LLM, fast and deterministic)

```yaml
playbook:
  enabled: true
  llm_enhance: false
```

### Full LLM-enhanced (best quality, requires API key)

```yaml
playbook:
  enabled: true
  llm_enhance: true

llm:
  provider: anthropic
  api_key: ${ANTHROPIC_API_KEY}
```

### Execution-focused (no detection sigs, no fallbacks)

```yaml
playbook:
  enabled: true
  include_detection_sigs: false
  max_fallbacks: 0
```

### Maximum detail

```yaml
playbook:
  enabled: true
  llm_enhance: true
  include_detection_sigs: true
  max_fallbacks: 5
```
