# iot-telemetry-streamer

[English](README.md) · [Українська](README.uk.md)

In-memory REST-сервіс телеметрії IoT-пристроїв на **FastAPI** (`iot/api.py`), що зберігає останні 1000 вимірів на кожен `device_id` у `deque` та обчислює min/max/avg температури.

---

## Ендпоїнти

- `GET /health` — Перевірка стану сервісу
- `POST /api/v1/telemetry` — Надіслати показник температури пристрою
- `GET /api/v1/telemetry/{device_id}` — Отримати зведені метрики min/max/avg

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn iot.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
