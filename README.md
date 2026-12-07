# AI Terminal Agent

A Terminal Bench / Harbor-style task repository containing a broken FastAPI inventory microservice environment that an agent must debug and fix.

## What it does

- Provides a containerized exercise environment with a FastAPI app under `environment/app/`.
- The task instructions (`instruction.md`, `task.toml`) describe the debugging goal: get the service running correctly on port `8080`.
- Includes a reference solution (`solution/solve.sh`) and automated tests (`tests/test_outputs.py`, `tests/test.sh`) used to validate fixes.

The repository is task-oriented (evaluation/training environment), not a production service.

## Tech stack

- Python / FastAPI (target app in environment)
- Docker
- Bash scripts
- Pytest-based test suite
- Harbor/Terminal Bench task format

## Project layout

- `environment/` – Docker environment and broken app code/config
- `solution/` – reference fix script
- `tests/` – test runner and functional tests
- `instruction.md` – task prompt
- `task.toml` – task configuration

## Setup

### Prerequisites

- Docker
- Harbor CLI (for running the task as intended)

## Run (Harbor workflow)

Run oracle (reference solution):

```bash
harbor run -p "." -a oracle
```

Run with an agent (example from repo README):

```bash
harbor run -p "." -a terminus-2 --model groq/moonshotai/kimi-k2-instruct-0905 -k 10 -n 10
```

## Usage example

Inspect the task prompt and environment before running:

```bash
cat instruction.md
ls environment/app
```

## Notes

- The app and tests are designed around diagnosing/fixing issues in the provided environment; see `instruction.md` and `tests/` for the exact expected behavior.
