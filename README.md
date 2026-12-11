# Backend_Truckit

FastAPI backend for Truckit. Shared context and the API contract live in Hub_Truckit.

## Run locally

```
python3.14 -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt
uvicorn app.main:app --reload
```

Health check: http://127.0.0.1:8000/api/v1/health
