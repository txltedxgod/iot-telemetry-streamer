# iot-telemetry-streamer

[English](README.md) · [Українська](README.uk.md)

In-memory IoT device telemetry REST service built with **FastAPI** (`iot/api.py`) using a bounded `deque(maxlen=1000)` per `device_id` to compute min, max, and average temperature statistics.

---

## Endpoints

- `GET /health` — Service health check
- `POST /api/v1/telemetry` — Ingest a device temperature reading
- `GET /api/v1/telemetry/{device_id}` — Query rolling min/max/avg metrics for a device

## Quick Start

```bash
pip install -r requirements.txt
uvicorn iot.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
