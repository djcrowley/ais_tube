# Tools

Python scripts for deterministic execution. Each tool does one thing reliably.

## Conventions
- Accept inputs via CLI args or a JSON config file
- Write outputs to `.tmp/` or directly to cloud (Google Sheets, Drive, etc.)
- Load credentials from `.env` via `python-dotenv`
- Print clear success/error messages so the agent can parse results
- Exit with code 0 on success, non-zero on failure

## Running tools
```
python tools/<script>.py [args]
```
