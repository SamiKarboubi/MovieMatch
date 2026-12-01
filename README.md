<div align="center">

# 🎬 MovieMatch

**The right movie, at the right moment.**

```text
╔════════════════════════════════════════════════════════════╗
║  ADMIT ONE · SINGLE SCREENING                              ║
║  ──────────────────────────────────────────────────────    ║
║  Feature  : the one you just couldn't pick                 ║
║  Screen   : localhost:3000                                 ║
║  Runtime  : one sentence in, seven movies out (at most)    ║
║  Seating  : unreserved · popcorn not included              ║
╚════════════════════════════════════════════════════════════╝
```

[Trailer](#trailer) ·
[Now showing](#now-showing) ·
[Behind the scenes](#behind-the-scenes) ·
[Roll the film](#roll-the-film) ·
[Deleted scenes](#deleted-scenes)

</div>

---

<a id="trailer"></a>

## 🎞️ Trailer

*Friday, 9:12 pm. The couch is ready, so is the blanket. Forty minutes later you are still
scrolling through thumbnails without pressing play.*

MovieMatch fixes that with a conversation. You type what you feel like watching, in your own
words:

> « Un thriller après 2010 avec une note IMDb supérieure à 7.5. »
> *(A thriller released after 2010 with an IMDb rating above 7.5.)*
>
> « Un film avec Christian Bale de moins de 2 heures. »
> *(A Christian Bale movie under 2 hours.)*
>
> « Quelque chose dans le style d'Interstellar. »
> *(Something in the style of Interstellar.)*

And you get **at most seven movies** that really match your criteria, with the poster, cast,
ratings, where to stream them in your country and the trailer.

> [!NOTE]
> The interface and movie data are in French (`TMDB_LANGUAGE=fr-FR`, `TMDB_REGION=FR`), since
> the app targets a French-speaking audience. Both settings can be changed in `backend/.env`.

### The golden rule: Claude writes the script, TMDB checks the facts

An LLM that recommends movies from memory will eventually make up a runtime, a rating or a
release year. Here, **Claude never picks a movie**. It only translates your sentence into
structured criteria (a Pydantic `MovieSearchIntent`). The backend then queries TMDB and OMDb
through the [`Grinv/tmdb-mcp`](https://github.com/Grinv/tmdb-mcp) MCP server, and
**re-checks every required constraint** against the movie's actual data.

When there is no exact match, MovieMatch says so. It never fills the gap with a movie that is
"close enough".

---

<a id="now-showing"></a>

## 🍿 Now showing

| | Feature | In short |
|---|---|---|
| 💬 | **Conversational search** | Genres, actors, directors, years, runtime, IMDb/TMDB ratings, streaming services, "in the style of"… |
| ✅ | **Zero made-up movies** | Hard constraints and soft preferences are kept apart, then checked a second time. |
| 📺 | **Where to watch** | Subscription, free, with ads, rent, buy (JustWatch via TMDB), plus the YouTube trailer. |
| ❤️ | **Favorites** | Up to 20 movies, in a guest session or in your account (PostgreSQL). |
| 🧭 | **Recommendations that fit you** | Your ten latest favorites push similar movies up, without ever bypassing your filters or a requested sort order. |
| 🎲 | **Welcome picks** | Five random movies on arrival to get your tastes started. |
| 🔐 | **Accounts** | Sign-up, log-in, secure sessions and merging of guest favorites. |
| 🚫 | **Off-topic, politely declined** | "Write me a poem" gets a fixed answer, with no movie search. |

---

<a id="behind-the-scenes"></a>

## 🎬 Behind the scenes

```text
React browser app (Vite)
      │ POST /api/recommendations
      ▼
FastAPI
  ├── Claude ─────────── classification + structured constraint extraction
  ├── deterministic engine: name → ID resolution, filtering, ranking
  ├── accounts, sessions, favorites ──► PostgreSQL
  └── stdio MCP client ──► tmdb-mcp ──► TMDB + OMDb
```

The MCP runs as a **`stdio` subprocess of the backend**. It starts on the first call that needs
it, shuts down with FastAPI and exposes no separate HTTP server.

### How a screening unfolds (pipeline)

1. FastAPI rejects empty messages and messages over the configured limit (200 characters by default).
2. The backend fetches the TMDB genres once with `get_movie_genres`. Claude receives these exact
   names in its prompt **and** as the allowed values of its schema, so an invented genre is
   impossible. Classification and extraction happen in **a single call**.
3. An off-topic request gets the fixed answer, without touching the catalog.
4. Genres, people, keywords, companies and streaming services are resolved to TMDB IDs.
5. `discover_movies`, `search_movies` or the similarity tools produce the candidates.
6. For an IMDb constraint, `get_movies(include_ratings=true)` enriches candidates via OMDb, then
   the backend applies the filter itself. TMDB's `min_rating` is **never** used in place of an
   IMDb rating.
7. `get_movie` and `get_movie_credits` provide the details, and every checkable constraint is
   checked again.
8. With favorites and no explicit sort order, `get_similar` pushes close candidates up. It adds
   no movie and replaces no filter.
9. At most seven matching movies are returned, never an approximate result.

### The technical cast

| Role | Technology |
|---|---|
| Interface | React 19, Vite, oxlint |
| API | FastAPI, Pydantic, Python 3.13 |
| Language understanding | Claude (`anthropic` SDK, structured outputs) |
| Movie data | TMDB + OMDb via `tmdb-mcp@0.11.0` (Node 22) |
| Persistence | PostgreSQL 17, psycopg, Argon2 password hashing |
| Delivery | Docker Compose, GitHub Actions, GHCR images |

---

<a id="roll-the-film"></a>

## ▶️ Roll the film

### Before the show

- Python 3.13, Node.js 22 (the MCP needs at least Node 20.11) and npm;
- Docker Desktop (PostgreSQL and Compose);
- an **Anthropic** API key;
- a **TMDB v4** "API Read Access Token";
- an **OMDb** key for IMDb, Rotten Tomatoes and Metacritic ratings.

Copy the example file, then fill in at least the keys and `DB_PASSWORD`:

```powershell
Copy-Item backend/.env.example backend/.env
```

> [!IMPORTANT]
> No secret is ever sent to the frontend or committed to Git. If `backend/.env` already exists,
> only add the missing variables without overwriting your keys.

<details>
<summary><strong>📋 All environment variables</strong></summary>

| Variable | Description |
|---|---|
| `ANTHROPIC_API_KEY` | Private Anthropic API key. |
| `ANTHROPIC_MODEL` | Claude model used for structured extraction (`claude-sonnet-5` by default). |
| `ANTHROPIC_TIMEOUT_SECONDS` | Maximum duration of a Claude call. |
| `ANTHROPIC_MAX_RETRIES` | Number of retries handled by the SDK. |
| `TMDB_API_TOKEN` | TMDB v4 read token, required for movie data. |
| `OMDB_API_KEY` | OMDb key, needed to filter on or display IMDb ratings. |
| `TMDB_LANGUAGE` | Language of titles, synopses and genres, `fr-FR` by default. |
| `TMDB_REGION` | Region for certifications and streaming services, `FR` by default. |
| `TMDB_MCP_COMMAND` | MCP command: `npx` locally, `tmdb-mcp` in Docker. |
| `TMDB_MCP_ARGS` | JSON array of arguments, `["-y","tmdb-mcp@0.11.0"]` by default. |
| `MCP_CALL_TIMEOUT_SECONDS` | Maximum duration of an MCP tool call. |
| `MAX_USER_MESSAGE_LENGTH` | Limit enforced by FastAPI and shown by React, `200` by default. |
| `MAX_RECOMMENDATIONS` | Maximum number of movies, seven by default and at most. |
| `MOVIE_CANDIDATE_LIMIT` | Maximum number of TMDB candidates examined, twenty at most. |
| `DEFAULT_MIN_VOTES` | Minimum number of TMDB votes for a "well-rated" request. |
| `CORS_ORIGINS` | Allowed frontend origins, comma-separated. |
| `AUTH_COOKIE_SECURE` | `false` over local HTTP, `true` behind HTTPS. |
| `AUTH_SESSION_HOURS` | Lifetime of a log-in session, `24` by default. |
| `DB_HOST` | `127.0.0.1` for a backend on your PC; Compose forces `db` inside Docker. |
| `DB_PORT` | PostgreSQL port, `5432` by default. |
| `DB_NAME` | Database name, `moviematch` by default. |
| `DB_USER` | Technical PostgreSQL login, `moviematch_app` by default. |
| `DB_PASSWORD` | **Required** PostgreSQL password, keep it secret. |
| `DB_CONNECT_TIMEOUT_SECONDS` | PostgreSQL connection timeout, `5` by default. |
| `GHCR_REPOSITORY` | Image repository, `samikarboubi/tp-agile` by default. |
| `IMAGE_TAG` | Shared GHCR image tag, ideally the short SHA of a validated push. |

</details>

### Option A: the express screening with Docker Compose

```powershell
docker compose --env-file backend/.env up --build -d
```

| What | Where |
|---|---|
| The app | <http://localhost:3000> |
| The API and its Swagger docs | <http://localhost:8000/docs> |

The backend container ships Node 22 and the pinned MCP package. PostgreSQL and its tables start
automatically, and the data lives in a named volume.

To browse the database with Adminer:

```powershell
docker compose --env-file backend/.env --profile tools up -d adminer
```

Open <http://localhost:8080>, choose PostgreSQL, server `db`, then `DB_USER`, `DB_PASSWORD` and
`DB_NAME`.

To use the images already published on GHCR without building anything:

```powershell
docker compose --env-file backend/.env -f docker-compose.ghcr.yml pull
docker compose --env-file backend/.env -f docker-compose.ghcr.yml up -d
```

### Option B: the director's cut (local development)

**Terminal 1: database and backend**

```powershell
docker compose --env-file backend/.env up -d db
python -m venv backend/.venv
.\backend\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r backend/requirements-dev.txt
Set-Location backend
python -m uvicorn app.main:app --reload --port 8000
```

FastAPI starts the MCP itself with `npx -y tmdb-mcp@0.11.0` on the first recommendation call,
passing it `TMDB_API_TOKEN`, `OMDB_API_KEY`, `TMDB_LANGUAGE` and `TMDB_REGION`. No third
terminal is needed.

**Terminal 2: frontend**

```powershell
Set-Location frontend
npm ci
npm run dev
```

Open <http://localhost:5173>. Vite forwards `/api` to <http://localhost:8000>.

<details>
<summary>Check on its own that the MCP starts</summary>

From a terminal where `TMDB_API_TOKEN` is set:

```powershell
npx -y tmdb-mcp@0.11.0
```

The process waits for JSON-RPC messages on its standard input. It printing nothing is normal.
Stop it with `Ctrl+C`.

</details>

---

## 🗣️ Try these lines

| You say… | MovieMatch understands… |
|---|---|
| « Un thriller après 2010, IMDb > 7.5 » *(a thriller after 2010, IMDb > 7.5)* | genre `Thriller`, year ≥ 2011, IMDb rating strictly above 7.5 (checked via OMDb) |
| « Un film avec Christian Bale de moins de 2 heures » *(a Christian Bale movie under 2 hours)* | required actor, runtime < 120 min |
| « Dans le style d'Interstellar » *(in the style of Interstellar)* | movies recommended for or similar to *Interstellar* |
| « Une comédie sans horreur, de préférence récente » *(a comedy without horror, preferably recent)* | `Comédie` required, `Horreur` excluded, recency as a soft preference |
| « Quelle est la capitale du Pérou ? » *(what is the capital of Peru?)* | off-topic: fixed answer, no search |

---

## ❤️ Favorites, accounts and welcome picks

**As a guest**, the heart button only keeps TMDB IDs in the tab's `sessionStorage` (20 movies at
most). The Favorites tab rebuilds the cards through `POST /api/movies/lookup`
(`{"ids":[603,27205]}`). If one card is temporarily unavailable, the others still show up and a
Retry button appears.

**With an account**, the account panel lets you sign up with a unique username, log in and log
out. Password rules are shown and checked as you type. Sign-up and log-in **import guest
favorites** without duplicates. If the account reaches 20 favorites, the rest stay in the guest
session and a message says so. A rejected log-in transfers nothing. Accounts, sessions and
favorites are stored **in PostgreSQL** and survive a backend restart.

**Personalization** only breaks ties: the backend uses your ten latest favorites to push similar
movies up among those that already match the search. If you ask for a specific order ("newest
first", "best IMDb rating"), that order is kept as is.

**Welcome picks** show up the first time the tab opens: five movies drawn at random from the
first five pages of popular movies (`discover_movies`, `include_adult=false`, vote threshold
kept). You can skip it at any time, even if the catalog is unavailable.
`moviematch:welcome-dismissed` in `sessionStorage` keeps it from showing again during the
session.

📚 Further reading: [authentication architecture and security](docs/authentication.md)
· [PostgreSQL, Adminer and GHCR guide](docs/database.md).

---

## 🧪 Quality control

```powershell
.\backend\.venv\Scripts\Activate.ps1
Set-Location backend
python -m pytest

Set-Location ../frontend
npm test
npm run lint
npm run build
```

Tests make **no real calls** to Claude, TMDB, OMDb or the MCP: everything is simulated. They
cover in particular:

- message validation, the off-topic guardrail and the seven-movie limit;
- required constraints (runtime, actor, IMDb, keywords, catalog genres);
- favorites: priority to similar movies, explicit sort order kept, partially unavailable cards;
- accounts: sessions, favorites isolation, merging at log-in, concurrent merges in PostgreSQL;
- on the frontend: password rules and sending guest favorites.

PostgreSQL tests use a dedicated database (`TEST_DB_*`). They run in CI and are skipped locally
when `TEST_DB_PASSWORD` is not set. GitHub Actions runs lint, tests and build on every PR to
`main`, then publishes the images to GHCR on every push to `main`.

---

<a id="deleted-scenes"></a>

## ✂️ Deleted scenes (V1 limitations)

What didn't make the final cut, and might come back in a sequel:

- **No streaming**: the answer shows up once every result has been validated.
- **A single TMDB page**: at most twenty candidates examined per search.
- **"Similar to…" + a required service, company or keyword**: the cross-check uses the first
  discovery page and can miss a movie that would have matched.
- **Preferences**: kept in the intent, but ranking mostly relies on TMDB order and explicit
  sorts. They never become silent exclusions.
- **IMDb**: a missing rating excludes the movie when an IMDb constraint is required. OMDb has a
  quota and doesn't know every title.
- **Similarity**: `get_similar` can be noisy. The pipeline tries `get_movie_recommendations`
  first.
- **Accounts**: no password recovery and no external identity check.
- **Deployment**: the Docker setup targets local testing. Public hosting needs HTTPS
  (`AUTH_COOKIE_SECURE=true`), a least-privilege PostgreSQL login and a backup strategy.

---

<div align="center">

## 🎞️ End credits

Built for the **Agile Methods** course (ING2).

Movie data: [TMDB](https://www.themoviedb.org/) · Ratings: [OMDb](https://www.omdbapi.com/) ·
Availability: JustWatch via TMDB · MCP bridge: [`Grinv/tmdb-mcp`](https://github.com/Grinv/tmdb-mcp)

<sub>This product uses the TMDB API but is not endorsed or certified by TMDB.</sub>

**No movies were made up during filming.** 🎬

</div>
