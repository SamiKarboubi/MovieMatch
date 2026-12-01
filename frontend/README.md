# React frontend

The movie search interface uses React and Vite. See the [main README](../README.md) for
configuring Claude, the MCP, TMDB and OMDb.

```powershell
cd frontend
npm ci
npm run dev
```

Open <http://localhost:5173>. The Vite proxy forwards `/api` to the backend at
<http://localhost:8000>.

```powershell
npm test
npm run lint
npm run build
```
