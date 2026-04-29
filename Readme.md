# RAG Silfex

A Retrieval-Augmented Generation (RAG) project built with **LangChain** and **LangGraph**.

---

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| **Git** | any | [git-scm.com](https://git-scm.com/downloads) |
| **Python** | **≥ 3.13** | [python.org](https://www.python.org/downloads/) |
| **uv** | latest | [docs.astral.sh/uv](https://docs.astral.sh/uv/getting-started/installation/) |

### Install uv (if not already installed)

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

---

## Clone the Repository

```bash
git clone https://github.com/your-org/RAG_Silfex.git
cd RAG_Silfex
```

> Replace `https://github.com/your-org/RAG_Silfex.git` with the actual repository URL.

---

## Environment Setup

### 1. Create the virtual environment & install dependencies

`uv` reads `pyproject.toml` automatically — no `requirements.txt` needed.

```bash
# Creates .venv and installs all project + dev dependencies in one step
uv sync
```

This will:
- Create a `.venv/` directory with Python 3.13
- Install all runtime dependencies (LangChain, FAISS, Chroma, etc.)
- Install dev dependencies (black, ruff, pytest, pre-commit)

### 2. Configure environment variables

Create a `.env` file in the project root with your API keys:

```bash
cp .env.example .env   # if an example file exists, otherwise create manually
```

```env
# .env
# Add the API key(s) required by the LLM / embedding provider you choose
YOUR_API_KEY=...
```

> The `.env` file is git-ignored and will **not** be committed.

---

## Running the Project

```bash
uv run python main.py
```

Or activate the virtual environment first:

```bash
# Windows (PowerShell)
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# Then run directly
python main.py
```

---

## Notebooks

Jupyter notebooks live in the `notebooks/` directory. To launch:

```bash
uv run jupyter notebook
```

Or open them directly in VS Code with the Jupyter extension.

---

## Development

### Linting & Formatting

```bash
uv run ruff check .          # Lint
uv run ruff check . --fix    # Lint + auto-fix
uv run black .               # Format
```

### Testing

```bash
uv run pytest
```

### Pre-commit Hooks

```bash
uv run pre-commit install    # Set up hooks (one-time)
uv run pre-commit run --all  # Run on all files
```

---

## Adding New Dependencies

```bash
# Add a runtime dependency
uv add <package-name>

# Add a dev-only dependency
uv add --group dev <package-name>

# Remove a dependency
uv remove <package-name>
```

These commands update `pyproject.toml` and `uv.lock` automatically.

---

## Project Structure

```
RAG_Silfex/
├── data/                # Documents for ingestion (git-ignored)
├── notebooks/           # Jupyter notebooks for experimentation
├── src/
│   └── app/             # Application source code
├── main.py              # Entry point
├── pyproject.toml       # Project config & dependencies (uv)
├── uv.lock              # Lockfile for reproducible installs
├── .env                 # API keys (git-ignored)
├── .python-version      # Pinned Python version (3.13)
└── .gitignore
```

---

## Key Dependencies

All dependencies are declared in `pyproject.toml`. Major categories include:

- **Framework** — LangChain, LangGraph
- **LLM / Embeddings / Vector Store** — multiple providers available; use whichever fits your setup
- **Dev Tools** — black, ruff, pytest, pre-commit

See `pyproject.toml` for the full list.
