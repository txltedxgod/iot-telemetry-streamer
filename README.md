# iot-telemetry-streamer

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/iot-telemetry-streamer/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/iot-telemetry-streamer/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory IoT device telemetry REST service built with **FastAPI** (`iot/api.py`) using a bounded `deque(maxlen=1000)` per `device_id` to compute min, max, and average temperature statistics.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `3` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
iot/ (__init__.py, api.py, streamer.py)
pyproject.toml
requirements.txt
tests/ (test_iot.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn iot.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/telemetry`
- `GET /api/v1/telemetry/{device_id}`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
