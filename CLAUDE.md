# Streamlit Example

A simple Streamlit demo app that renders an interactive spiral chart.

## Stack

- Python 3.11
- Streamlit
- Altair (charting)
- Pandas

## Running locally

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

App runs at http://localhost:8501.

## Running in GitHub Codespaces

Open the repo in Codespaces — the devcontainer will automatically:
1. Install Python dependencies
2. Install Node.js (LTS) and Claude Code CLI (`claude`)
3. Start the Streamlit server on port 8501

## Using Claude Code CLI

Once the Codespace is running, open a terminal and type:

```bash
claude
```

You'll be prompted to authenticate with your Anthropic API key on first run.

## Project structure

- `streamlit_app.py` — main app
- `requirements.txt` — Python dependencies
- `.devcontainer/devcontainer.json` — Codespaces/devcontainer config
