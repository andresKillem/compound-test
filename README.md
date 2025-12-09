# Task Manager API

A simple REST API for managing tasks.

## Stack
- Python 3.11
- FastAPI
- SQLite

## Run

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

## Endpoints

- `GET /tasks` - List all tasks
- `POST /tasks` - Create a task
- `GET /tasks/{id}` - Get a task
- `DELETE /tasks/{id}` - Delete a task
