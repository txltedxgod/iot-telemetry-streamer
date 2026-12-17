# iot-telemetry-streamer

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/iot-telemetry-streamer/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/iot-telemetry-streamer/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory REST-сервіс телеметрії IoT-пристроїв на **FastAPI** (`iot/api.py`), що зберігає останні 1000 вимірів на кожен `device_id` у `deque` та обчислює min/max/avg температури.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `3` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
iot/ (__init__.py, api.py, streamer.py)
pyproject.toml
requirements.txt
tests/ (test_iot.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn iot.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `POST /api/v1/telemetry`
- `GET /api/v1/telemetry/{device_id}`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
