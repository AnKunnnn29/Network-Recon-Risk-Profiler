# Development Guide

## Architecture

```text
Safety gate
  -> parallel TCP scan, DNS enumeration, banner/TLS inspection
  -> explainable Isolation Forest risk profile
  -> offline or AI Markdown report
  -> FastAPI/dashboard

Authorized log file
  -> rule-based detectors
  -> deduplicated alert outputs and optional notifications
```

## Local Development

```bash
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests -v
python -m coverage run -m unittest discover -s tests
python -m coverage report --fail-under=80
python -m compileall -q test_api.py .pi/tools
uvicorn api_server:app --app-dir .pi/tools --reload
```

Open `http://127.0.0.1:8000` for the dashboard and `/docs` for OpenAPI.

## Safety Model

- Non-allowlisted targets are blocked by default.
- The API ignores a client's `authorized=true` unless
  `ALLOW_NON_ALLOWLISTED_TARGETS=true` is configured on the server.
- `API_KEY` optionally protects API endpoints through `X-API-Key`.
- Port lists are restricted to `1..65535` and at most 4096 ports.
- Reports can be forced offline with `--offline`.

## Quality Gates

- Unit and integration tests cover validation, monitoring deduplication,
  risk scoring, offline end-to-end pipeline execution, and API behavior.
- GitHub Actions tests Python 3.12 and 3.13, compiles all modules, checks
  dependencies, and rejects common committed secret formats.
- Docker runs the dashboard/API with persistent triage, result, and alert
  directories.

## Extension Points

- Add service signatures in `recon/banner_grabber.py`.
- Add defensive log rules in `monitoring/detectors.py`.
- Add explainable risk features in `risk/risk_features.py` and update the
  baseline vectors in `risk/risk_model.py`.
- Run `python .pi/tools/evaluate_models.py` after risk model changes and compare
  precision, recall, and false-positive rate.
- Keep offensive actions, brute forcing, exploitation, and bypass behavior
  outside this project.
