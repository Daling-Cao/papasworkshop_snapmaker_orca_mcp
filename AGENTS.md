# Papa's Workshop MCP

This file is the single source of project rules. Read docs/memory/handoff.md and docs/memory/decisions.md before starting work. Update the handoff at the end of each session. Record significant decisions with date, agent, rationale and rejected approaches.

## Development

Use Python 3.11+ in an activated virtual environment. Run from the repository root.

- Install dependencies with `python -m pip install -e ".[test]"`.
- Configure the slicer, model and output paths as described in README.md. Check with `snapmaker-u1-mcp health`.
- Start the stdio server with `snapmaker-u1-mcp`.
- Run tests with `python -m pytest`.
- Build a wheel with `python -m pip wheel --no-deps . -w dist`.

Keep private models, credentials, local MCP configuration and generated runs out of Git. Preserve upstream attribution and test changes with small fixtures. Distinguish slicing from physical printer operations.
