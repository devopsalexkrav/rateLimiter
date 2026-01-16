# Rate Limiter API

Простой rate limiter на FastAPI + Redis с использованием алгоритма скользящего окна (Sliding Window).

## Запуск

```bash
# Запуск Redis
docker-compose up -d

# Запуск приложения
uvicorn main:app --reload
```

## Эндпоинты

| Метод | URL | Лимит |
|-------|-----|-------|
| POST | `/sql_code` | 5 запросов / 5 сек |
| POST | `/python_code` | 3 запроса / 10 сек |

## Пример запроса

```bash
curl -X POST http://127.0.0.1:8000/sql_code \
  -H "Content-Type: application/json" \
  -d '{"code": "SELECT * FROM users"}'
```

При превышении лимита возвращается `429 Too Many Requests`.
