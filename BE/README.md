# BE (FastAPI Todo API Skeleton)

Minimal FastAPI project scaffold managed by Poetry.

## Project Layout

```
BE/
  pyproject.toml
  src/
    be/
      __init__.py
      main.py  <- ASGI app: be.main:app
  tests/
```

## Prerequisites

- Python >= 3.12
- Poetry installed

## Setup Sequence

1. In `BE/` run:
   ```sh
   poetry install
   ```
   Creates `.venv/` and installs dependencies from [pyproject.toml](BE/pyproject.toml).
2. Activate the virtualenv:
   ```sh
   source .venv/bin/activate
   ```
3. (Optional) Run install again inside the activated venv:
   ```sh
   poetry install
   ```
   (confirms environment sync.)
4. Run the app:
   ```sh
   poetry run uvicorn be.main:app --reload
   ```
   Or:
   ```sh
   PYTHONPATH=src poetry run uvicorn be.main:app --reload
   ```

## ASGI App

App object: `app` in [`be.main`](BE/src/be/main.py) (import path `be.main:app`).

## Test Requests

```sh
curl 'http://127.0.0.1:8000/'
curl 'http://127.0.0.1:8000/items/1'
curl 'http://127.0.0.1:8000/items/1?q=demo'
```

## Docs

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## Optional Env Activation Notes

You can skip manual activation and just use `poetry run ...`. Activation is a preference.

## Cleaning

```sh
rm -rf .venv
poetry install
```

## Common Issue

Import error using `src.main:app`: correct path is `be.main:app` (file at `src/be/main.py`).
