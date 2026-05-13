# Contributing to joinly

Thank you for your interest in contributing to joinly! This document outlines the process for contributing to this project.

## Development Setup

### Prerequisites

- Python 3.12+
- [uv](https://github.com/astral-sh/uv) for package management
- Docker (for running the application)

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/yl-emon-coder/zoombot.git
cd zoombot
```

2. Install dependencies using uv:
```bash
uv sync
```

3. Activate the virtual environment:
```bash
source .venv/bin/activate
```

4. Download required assets (models, voices):
```bash
uv run scripts/download_assets.py
```

### Using Dev Container

For a consistent development environment, use the DevContainer:

1. Install the [DevContainer Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) for VS Code
2. Open the repository in VS Code
3. Choose **Reopen in Container** when prompted

The dev container will automatically install all dependencies and download required assets.

## Code Style

This project uses:

- **Ruff** for linting and formatting
- **Pyright** for type checking
- **Google-style** docstrings

You can run the linting and formatting tools:

```bash
# Format code
uv run ruff format .

# Lint code
uv run ruff check .

# Type check
uv run pyright
```

## Testing

Run the test suite:

```bash
uv run pytest
```

## Submitting Changes

1. Create a new branch for your feature or fix:
```bash
git checkout -b feature/my-new-feature
```

2. Make your changes and commit them:
```bash
git add .
git commit -m "Description of your changes"
```

3. Push your branch:
```bash
git push -u origin feature/my-new-feature
```

4. Open a Pull Request on GitHub

## Code of Conduct

Please be respectful and considerate of others when contributing to this project.

## Getting Help

If you need help:

- Open an issue on GitHub
- Join our [Discord community](https://discord.com/invite/AN5NEBkS4d)