# Market Research Crew

A small CrewAI-based template that runs a team of AI agents to perform market research and generate reports.

This repository provides a minimal, extensible setup using CrewAI conventions. It includes agent and task configuration, a simple `main` runner, and a custom tool placeholder.

**Quick overview**
- Language: Python 3.10–3.13
- Framework: CrewAI (crewai) — agents & tasks described in YAML under `src/market_research_crew/config/`

## Prerequisites
- Python 3.10, 3.11, or 3.12
- An OpenAI (or other LLM) API key if you plan to run agents that call external models.

## Setup (quick)
From the project root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install uv crewai crewai-tools
```

If the project provides a `uv` workflow, you can also use:

```powershell
pip install uv
uv sync
uv lock
uv install
```

Create a `.env` file in the project root and set your API key(s):

```text
OPENAI_API_KEY=...
MODEL=...
SERPER_API_KEY=...
# other keys as needed
```

## Run (examples)
- Run via the provided runner:

```powershell
python -m src.market_research_crew.main
```

- Or use CrewAI CLI (if installed):

```powershell
crewai run
```

The default `main` includes a sample `inputs` dict. Edit `src/market_research_crew/main.py` to change inputs or wire up other workflows.

## Project structure
- `src/market_research_crew/crew.py` — Crew class that wires agents and tasks
- `src/market_research_crew/main.py` — Simple runner that calls `MarketResearchCrew().crew().kickoff()`
- `src/market_research_crew/config/agents.yaml` — Agent definitions
- `src/market_research_crew/config/tasks.yaml` — Task definitions
- `src/market_research_crew/tools/custom_tool.py` — Example custom tool
- `knowledge/`, `reports/`, `tests/` — supporting files and outputs

## Customize
- Edit `src/market_research_crew/config/agents.yaml` to add/adjust agent roles or LLM settings.
- Edit `src/market_research_crew/config/tasks.yaml` to change tasks, expected outputs, and flow.
- Implement additional tools under `src/market_research_crew/tools/` and add them to agents in `crew.py`.

## Testing & development
- Run unit tests (if any):

```powershell
pytest -q
```

- Use verbose logging during development by toggling `verbose=True` in `crew.py` or agent configs.

## Contributing
- Fork the repo, create a branch, and send a PR. Keep changes focused and add tests for new behavior.

## License & Contact
- This project is provided as a template — add a LICENSE file if you intend to publish.
- Questions or help: open an issue or contact the repository maintainer.

---

If you want, I can also:
- run the project locally to verify it starts, or
- expand the README with a step-by-step example showing how to add a new agent and task.
