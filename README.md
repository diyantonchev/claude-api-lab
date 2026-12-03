# Claude API Lab

## Setup

1. Install dependencies with `uv sync`.
2. Create a `.env` file with your API key: `ANTHROPIC_API_KEY=your-key`.
3. Open the notebooks in `notebooks/` with any Jupyter-compatible editor and use the project's `.venv` as the kernel.

## Structure

- `notebooks/`: one notebook per lesson.
- `src/claude_api_lab/`: shared helper code, imported in the notebooks as `claude_api_lab`.
