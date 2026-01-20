# FastAPI + Redis Cache Example

This project demonstrates how to use **Redis as a caching layer** in a **FastAPI** application. The API fetches data from an external service, stores it in Redis, and serves cached data on subsequent requests to improve performance and reduce external API calls.

---

## Features

- FastAPI-based REST API
- Redis used as an in-memory cache
- Async HTTP calls using `httpx`
- Automatic cache population
- Clean startup and shutdown lifecycle handling

---

## Architecture

```
Client
  |
  v
FastAPI Application
  |
  |-- Redis (Cache)
  |
  |-- External API (JSONPlaceholder)
```

---

## Tech Stack

- **Python** 3.11+
- **FastAPI**
- **Redis**
- **httpx**
- **Uvicorn**

---

## Project Structure

```
RedisFastAPI/
├── app/
│   └── main.py
├── venv/
├── requirements.txt
└── README.md
```

---

## Prerequisites

- Python 3.11 or newer
- Redis installed and running
- macOS / Linux / Windows

---

## Install Redis

### macOS (Homebrew)

```bash
brew install redis
brew services start redis
```

Verify Redis:

```bash
redis-cli ping
```

Expected output:

```
PONG
```

---

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install redis-server
sudo systemctl start redis
```

---

## Setup Virtual Environment

```bash
python -m venv venv
source venv/bin/activate
```

---

## Install Dependencies

Create `requirements.txt`:

```
fastapi
uvicorn
redis
httpx
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Run the Application

```bash
uvicorn app.main:app --reload
```

Application will be available at:

```
http://127.0.0.1:8000
```

---

## Test the API

### First request (cache miss)

```bash
curl http://127.0.0.1:8000/entries
```

- Fetches data from external API
- Stores response in Redis

---

### Second request (cache hit)

```bash
curl http://127.0.0.1:8000/entries
```

- Data served directly from Redis
- No external API call

---

## Verify Redis Cache

```bash
redis-cli
GET entries
```

You should see cached JSON data.

---

## Why Use Redis Caching

| Benefit | Description |
|------|------------|
| Performance | In-memory access is extremely fast |
| Reduced Latency | Avoid repeated external API calls |
| Scalability | Shared cache across workers |
| Reliability | API continues serving cached data |

---

## Recommended Improvements

### Add Cache Expiry (TTL)

```python
app.state.redis.setex("entries", 60, json.dumps(data))
```

Expires cache after 60 seconds.

---

### Use Async Redis (Production)

```python
from redis.asyncio import Redis
```

---

### Use Redis URL

```python
Redis.from_url("redis://localhost:6379/0")
```

---

## Common Issues

### Redis connection refused
- Redis service not running
- Incorrect host or port

### JSON decode errors
- Redis stores bytes
- Always use `json.dumps()` / `json.loads()`

---

## When to Use Redis Cache

✅ External APIs  
✅ Read-heavy workloads  
✅ Rate-limited services  
❌ Frequently changing data  
❌ Critical transactional data  

---

## Summary

- FastAPI handles incoming requests
- Redis acts as a high-speed cache
- httpx performs async external API calls
- Caching improves speed, reliabili