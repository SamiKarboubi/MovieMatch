# FastAPI backend

See the [main README](../README.md) for environment variables, the MCP and running the whole
application. The [PostgreSQL guide](../docs/database.md) covers configuration, Adminer and the
GHCR images.

From the project root:

```powershell
Copy-Item backend/.env.example backend/.env
# Fill in the keys and DB_PASSWORD before running the next commands.
docker compose --env-file backend/.env up -d db
python -m venv backend/.venv
.\backend\.venv\Scripts\Activate.ps1
pip install -r backend/requirements-dev.txt
cd backend
python -m uvicorn app.main:app --reload --port 8000
```

Fill in the keys in `backend/.env` before running a real search. The API exposes `/health`,
`/docs`, `/api/config` and `/api/recommendations`. The `tmdb-mcp` server is started
automatically as a subprocess on the first call that needs it.

Do not overwrite an existing `.env`; add the missing variables instead. The backend creates the
PostgreSQL tables at startup and refuses to start without `DB_PASSWORD` or database access.

To run the tests:

```powershell
python -m pytest
```
