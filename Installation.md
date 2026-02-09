# Installation

## Prerequisites

- Python 3.11 or higher
- pip package manager

## From Source

```bash
# Clone the repository
git clone https://github.com/Su1ph3r/ariadne.git
cd ariadne

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install with development dependencies
pip install -e ".[dev]"

# Verify installation
ariadne --version
```

## Using Docker

```bash
# Build the image
docker build -t ariadne .

# Run with docker-compose (recommended)
docker-compose up -d

# Or run directly
docker run -p 8443:8443 -v ./data:/app/data:ro ariadne
```

## Verifying the Install

```bash
# Check version
ariadne --version

# List available parsers
ariadne parsers list

# Validate scan data without running full analysis
ariadne analyze ./scan_data/ --dry-run
```
