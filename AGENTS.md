# Repository Guidelines

## Project Structure & Module Organization
Backend Python services live under `src/`, grouped by capability (e.g., `ingestion_parsing`, `storage_indexing`, `rag_orchestration`, `api`). Frontend code sits in `frontend/` (Next.js app, components, and shared libs). Automated tests mirror the backend layout in `tests/`, and `docs/` plus `docs_site/` hold contributor guides. Helper utilities and local orchestration live in `scripts/`, while assets for marketing/UI previews reside in `assets/`. Treat generated artifacts such as `htmlcov/`, `uploads/`, and `tmp/` as disposable.

## Build, Test, and Development Commands
Bring up infrastructure with `docker-compose up -d` (PostgreSQL + Redis). Start the backend via `source venv/bin/activate && ./scripts/run_dev.sh`, which loads env vars and the FastAPI server with hot reload. Launch the frontend from `frontend/` using `npm run dev`. Run targeted maintenance through helper scripts like `./scripts/check_db_status.sh` (database health) and `python scripts/generate_embeddings.py --tenant-id 1` (refresh vector stores). For production builds: `pip install -e .` for the backend package and `npm run build && npm run start` for the frontend.

## Coding Style & Naming Conventions
Python code targets 3.12, uses 4-space indentation, and honors a 100-character limit enforced by Ruff (`ruff check src tests`). Keep modules and functions snake_case, classes PascalCase, and constants UPPER_SNAKE. Always annotate public functions; strict mypy (`mypy src`) is required before merging. Prefer pathlib objects over os paths and structured logging via `structlog`. Frontend code follows Next.js + TypeScript defaults with ESLint (`npm run lint`), Tailwind utility classes, and kebab-case route segments.

## Testing Guidelines
Pytest is the canonical runner: `pytest` executes strict-marked suites with coverage reports (`--cov=src --cov-fail-under=80`). Organize tests as `tests/<module>/test_<feature>.py`, using `@pytest.mark.unit` for fast checks and `@pytest.mark.integration` when PostgreSQL or external services are required; skip slow suites locally unless they touch your change. Async behaviour is auto-managed via `pytest-asyncio`, so rely on `async def test_*` instead of event loops. Use `npm test` or storybook snapshots only if you add frontend logic; otherwise, exercise flows via Cypress before screenshots.

## Commit & Pull Request Guidelines
The history follows Conventional Commits (`feat(api): add batch retry endpoint`, `fix: patch storage leak`). Keep subjects ≤72 characters, describe the change + motivation in the body, and reference issues using `Refs #123` when applicable. Every PR should include: summary of behavior, database or migration notes, verification evidence (`pytest`, `npm run lint`, screenshots for UI), and links to updated docs. Squash noisy commits locally; reviewers expect lint, type check, and tests to pass in CI.
