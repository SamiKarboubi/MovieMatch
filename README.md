<div align="center">

# 🎬 MovieMatch

**Le bon film, au bon moment.**

```text
╔════════════════════════════════════════════════════════════╗
║  TICKET D'ENTRÉE · SÉANCE UNIQUE                           ║
║  ──────────────────────────────────────────────────────    ║
║  Film      : celui que vous n'arriviez pas à choisir       ║
║  Salle     : localhost:3000                                ║
║  Durée     : une phrase pour décrire, sept films au plus   ║
║  Placement : libre · pop-corn non fourni                   ║
╚════════════════════════════════════════════════════════════╝
```

[Bande-annonce](#bande-annonce) ·
[Au programme](#au-programme) ·
[En coulisses](#en-coulisses) ·
[Lancer la projection](#lancer-la-projection) ·
[Scènes coupées](#scenes-coupees)

</div>

---

<a id="bande-annonce"></a>

## 🎞️ Bande-annonce

*Vendredi, 21 h 12. Le canapé est prêt, le plaid aussi. Quarante minutes plus tard, vous
faites encore défiler des vignettes sans rien lancer.*

MovieMatch règle ce problème par une conversation. Vous écrivez ce dont vous avez envie, en
français et avec vos mots :

> « Un thriller après 2010 avec une note IMDb supérieure à 7.5. »
> « Un film avec Christian Bale de moins de 2 heures. »
> « Quelque chose dans le style d'Interstellar. »

Et vous obtenez **au plus sept films** qui respectent vraiment vos critères, avec l'affiche, le
casting, les notes, les plateformes où les voir en France et la bande-annonce.

### La règle d'or : Claude écrit le scénario, TMDB vérifie les faits

Un LLM qui recommande des films de mémoire finit par inventer une durée, une note ou une
année. Ici, **Claude ne choisit jamais un film**. Il se contente de traduire votre phrase en
critères structurés (un `MovieSearchIntent` Pydantic). Le backend interroge ensuite TMDB et
OMDb à travers le serveur MCP [`Grinv/tmdb-mcp`](https://github.com/Grinv/tmdb-mcp), puis
**revérifie chaque contrainte obligatoire** sur la fiche réelle du film.

S'il n'y a pas de correspondance exacte, MovieMatch le dit. Il ne bouche jamais les trous avec
un film « à peu près ».

---

<a id="au-programme"></a>

## 🍿 Au programme

| | Fonctionnalité | En bref |
|---|---|---|
| 💬 | **Recherche conversationnelle** | Genres, acteurs, réalisateurs, années, durée, notes IMDb/TMDB, plateformes, « dans le style de »… |
| ✅ | **Zéro film inventé** | Contraintes obligatoires et simples préférences sont séparées, puis contrôlées une seconde fois. |
| 📺 | **Où le voir** | Abonnement, gratuit, avec pub, location, achat (JustWatch via TMDB), plus la bande-annonce YouTube. |
| ❤️ | **Favoris** | Jusqu'à 20 films, en session visiteur ou dans votre compte (PostgreSQL). |
| 🧭 | **Recommandations qui vous ressemblent** | Vos dix derniers favoris font remonter les films proches, sans jamais contourner vos filtres ni un tri demandé. |
| 🎲 | **Sélection de bienvenue** | Cinq films tirés au hasard à l'arrivée pour amorcer vos goûts. |
| 🔐 | **Comptes** | Inscription, connexion, sessions sécurisées et fusion des favoris visiteurs. |
| 🚫 | **Hors sujet poliment refusé** | « Écris-moi un poème » reçoit une réponse fixe, sans recherche de films. |

---

<a id="en-coulisses"></a>

## 🎬 En coulisses

```text
Navigateur React (Vite)
      │ POST /api/recommendations
      ▼
FastAPI
  ├── Claude ─────────── classification + extraction structurée des contraintes
  ├── moteur déterministe : résolution des noms → IDs, filtrage, classement
  ├── comptes, sessions, favoris ──► PostgreSQL
  └── client MCP stdio ──► tmdb-mcp ──► TMDB + OMDb
```

Le MCP tourne comme **sous-processus `stdio` du backend**. Il démarre au premier appel qui en
a besoin, se ferme avec FastAPI et n'expose aucun serveur HTTP séparé.

### Le déroulé d'une séance (pipeline)

1. FastAPI refuse les messages vides ou plus longs que la limite configurée (200 caractères par défaut).
2. Le backend récupère une fois les genres TMDB avec `get_movie_genres`. Claude reçoit ces noms
   exacts dans son prompt **et** comme valeurs autorisées de son schéma, ce qui rend un genre
   inventé impossible. Classification et extraction se font dans **un seul appel**.
3. Une demande hors sujet reçoit la réponse fixe, sans appel au catalogue.
4. Genres, personnes, mots-clés, sociétés et plateformes sont résolus en identifiants TMDB.
5. `discover_movies`, `search_movies` ou les outils de similarité produisent les candidats.
6. Pour une contrainte IMDb, `get_movies(include_ratings=true)` enrichit les candidats via OMDb,
   puis le backend applique lui-même le filtre. `min_rating` de TMDB n'est **jamais** utilisé à
   la place d'une note IMDb.
7. `get_movie` et `get_movie_credits` donnent les détails, et chaque contrainte vérifiable est
   recontrôlée.
8. Avec des favoris et sans tri explicite, `get_similar` fait remonter les candidats proches. Il
   n'ajoute aucun film et ne remplace aucun filtre.
9. Au plus sept films conformes sont renvoyés, sans résultat approximatif.

### Le casting technique

| Rôle | Technologie |
|---|---|
| Interface | React 19, Vite, oxlint |
| API | FastAPI, Pydantic, Python 3.13 |
| Compréhension du langage | Claude (SDK `anthropic`, sorties structurées) |
| Données films | TMDB + OMDb via `tmdb-mcp@0.11.0` (Node 22) |
| Persistance | PostgreSQL 17, psycopg, mots de passe Argon2 |
| Livraison | Docker Compose, GitHub Actions, images GHCR |

---

<a id="lancer-la-projection"></a>

## ▶️ Lancer la projection

### Avant la séance

- Python 3.13, Node.js 22 (le MCP demande au minimum Node 20.11) et npm ;
- Docker Desktop (PostgreSQL et Compose) ;
- une clé **Anthropic** ;
- un token **TMDB v4** « API Read Access Token » ;
- une clé **OMDb** pour les notes IMDb, Rotten Tomatoes et Metacritic.

Copiez le fichier d'exemple, puis renseignez au moins les clés et `DB_PASSWORD` :

```powershell
Copy-Item backend/.env.example backend/.env
```

> [!IMPORTANT]
> Aucun secret ne part vers le frontend ni dans Git. Si `backend/.env` existe déjà, ajoutez
> seulement les variables manquantes sans écraser vos clés.

<details>
<summary><strong>📋 Toutes les variables d'environnement</strong></summary>

| Variable | Description |
|---|---|
| `ANTHROPIC_API_KEY` | Clé privée de l'API Anthropic. |
| `ANTHROPIC_MODEL` | Modèle Claude utilisé pour l'extraction structurée (`claude-sonnet-5` par défaut). |
| `ANTHROPIC_TIMEOUT_SECONDS` | Délai maximal d'un appel Claude. |
| `ANTHROPIC_MAX_RETRIES` | Nombre de nouvelles tentatives gérées par le SDK. |
| `TMDB_API_TOKEN` | Token de lecture v4 TMDB, obligatoire pour les données de films. |
| `OMDB_API_KEY` | Clé OMDb, nécessaire pour filtrer ou afficher les notes IMDb. |
| `TMDB_LANGUAGE` | Langue des titres, synopsis et genres, par défaut `fr-FR`. |
| `TMDB_REGION` | Région des certifications et plateformes, par défaut `FR`. |
| `TMDB_MCP_COMMAND` | Commande du MCP : `npx` en local, `tmdb-mcp` dans Docker. |
| `TMDB_MCP_ARGS` | Tableau JSON des arguments, par défaut `["-y","tmdb-mcp@0.11.0"]`. |
| `MCP_CALL_TIMEOUT_SECONDS` | Délai maximal d'un appel de tool MCP. |
| `MAX_USER_MESSAGE_LENGTH` | Limite validée par FastAPI et affichée par React, par défaut `200`. |
| `MAX_RECOMMENDATIONS` | Nombre maximal de films, sept par défaut et au maximum. |
| `MOVIE_CANDIDATE_LIMIT` | Nombre maximal de candidats TMDB examinés, vingt au maximum. |
| `DEFAULT_MIN_VOTES` | Nombre minimal de votes TMDB pour une demande « bien notée ». |
| `CORS_ORIGINS` | Origines frontend autorisées, séparées par des virgules. |
| `AUTH_COOKIE_SECURE` | `false` en HTTP local, `true` derrière HTTPS. |
| `AUTH_SESSION_HOURS` | Durée d'une session de connexion, par défaut `24`. |
| `DB_HOST` | `127.0.0.1` pour un backend sur le PC ; Compose impose `db` dans Docker. |
| `DB_PORT` | Port PostgreSQL, par défaut `5432`. |
| `DB_NAME` | Nom de la base, par défaut `moviematch`. |
| `DB_USER` | Compte PostgreSQL technique, par défaut `moviematch_app`. |
| `DB_PASSWORD` | Mot de passe PostgreSQL **obligatoire**, à garder secret. |
| `DB_CONNECT_TIMEOUT_SECONDS` | Délai de connexion PostgreSQL, par défaut `5`. |
| `GHCR_REPOSITORY` | Dépôt des images, par défaut `samikarboubi/tp-agile`. |
| `IMAGE_TAG` | Tag commun des images GHCR, idéalement le SHA court d'un push validé. |

</details>

### Option A : la séance express avec Docker Compose

```powershell
docker compose --env-file backend/.env up --build -d
```

| Quoi | Où |
|---|---|
| L'application | <http://localhost:3000> |
| L'API et sa doc Swagger | <http://localhost:8000/docs> |

Le conteneur backend embarque Node 22 et le paquet MCP épinglé. PostgreSQL et ses tables
démarrent automatiquement, et les données restent dans un volume nommé.

Pour regarder la base dans le navigateur avec Adminer :

```powershell
docker compose --env-file backend/.env --profile tools up -d adminer
```

Ouvrez <http://localhost:8080>, choisissez PostgreSQL, le serveur `db`, puis `DB_USER`,
`DB_PASSWORD` et `DB_NAME`.

Pour utiliser les images déjà publiées sur GHCR sans rien compiler :

```powershell
docker compose --env-file backend/.env -f docker-compose.ghcr.yml pull
docker compose --env-file backend/.env -f docker-compose.ghcr.yml up -d
```

### Option B : la version réalisateur (développement local)

**Terminal 1 : base de données et backend**

```powershell
docker compose --env-file backend/.env up -d db
python -m venv backend/.venv
.\backend\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r backend/requirements-dev.txt
Set-Location backend
python -m uvicorn app.main:app --reload --port 8000
```

FastAPI lance lui-même le MCP avec `npx -y tmdb-mcp@0.11.0` au premier appel de
recommandation, en lui transmettant `TMDB_API_TOKEN`, `OMDB_API_KEY`, `TMDB_LANGUAGE` et
`TMDB_REGION`. Aucun troisième terminal n'est donc nécessaire.

**Terminal 2 : frontend**

```powershell
Set-Location frontend
npm ci
npm run dev
```

Ouvrez <http://localhost:5173>. Vite transmet `/api` à <http://localhost:8000>.

<details>
<summary>Vérifier séparément que le MCP démarre</summary>

Depuis un terminal où `TMDB_API_TOKEN` est défini :

```powershell
npx -y tmdb-mcp@0.11.0
```

Le processus attend des messages JSON-RPC sur son entrée standard. Qu'il n'affiche rien est
normal. Arrêtez-le avec `Ctrl+C`.

</details>

---

## 🗣️ Essayez ces répliques

| Vous dites… | MovieMatch comprend… |
|---|---|
| « Un thriller après 2010, IMDb > 7.5 » | genre `Thriller`, année ≥ 2011, note IMDb strictement supérieure à 7.5 (vérifiée via OMDb) |
| « Un film avec Christian Bale de moins de 2 heures » | acteur obligatoire, durée < 120 min |
| « Dans le style d'Interstellar » | films recommandés ou similaires à *Interstellar* |
| « Une comédie sans horreur, de préférence récente » | `Comédie` obligatoire, `Horreur` exclue, récence en simple préférence |
| « Quelle est la capitale du Pérou ? » | hors sujet : réponse fixe, aucune recherche |

---

## ❤️ Favoris, comptes et sélection de bienvenue

**En visiteur**, le bouton cœur garde seulement les identifiants TMDB dans le
`sessionStorage` de l'onglet (20 films au plus). L'onglet « Favoris » reconstruit les fiches
via `POST /api/movies/lookup` (`{"ids":[603,27205]}`). Si une fiche est momentanément
indisponible, les autres s'affichent quand même et un bouton « Réessayer » apparaît.

**Avec un compte**, « Mon compte » permet de s'inscrire avec un nom d'utilisateur unique, de se
connecter et de se déconnecter. Les conditions du mot de passe sont affichées et vérifiées
pendant la saisie. L'inscription et la connexion **importent les favoris visiteurs** sans
doublon. Si le compte atteint 20 favoris, le reste demeure dans la session visiteur et un
message l'indique. Une authentification refusée ne transfère rien. Comptes, sessions et favoris
sont stockés **dans PostgreSQL** et survivent au redémarrage du backend.

**La personnalisation** ne sert qu'à départager : le backend utilise vos dix derniers favoris
pour faire remonter les films proches parmi ceux qui respectent déjà la recherche. Si vous
demandez un ordre précis (« les plus récents », « les mieux notés sur IMDb »), cet ordre est
respecté tel quel.

**La sélection de bienvenue** s'affiche à la première ouverture de l'onglet : cinq films tirés
au hasard parmi les cinq premières pages de films populaires (`discover_movies`,
`include_adult=false`, seuil de votes conservé). Vous pouvez la passer à tout moment, même si
le catalogue est indisponible. `moviematch:welcome-dismissed` dans `sessionStorage` évite de la
réafficher pendant la session.

📚 Pour aller plus loin : [architecture et sécurité de l'authentification](docs/authentication.md)
· [guide PostgreSQL, Adminer et GHCR](docs/database.md).

---

## 🧪 Contrôle qualité

```powershell
.\backend\.venv\Scripts\Activate.ps1
Set-Location backend
python -m pytest

Set-Location ../frontend
npm test
npm run lint
npm run build
```

Les tests ne font **aucun appel réel** à Claude, TMDB, OMDb ou au MCP : tout est simulé. Ils
couvrent notamment :

- la validation des messages, le garde-fou hors sujet et la limite de sept films ;
- le respect des contraintes obligatoires (durée, acteur, IMDb, mots-clés, genres du catalogue) ;
- les favoris : priorité aux films similaires, tri explicite respecté, fiches partiellement indisponibles ;
- les comptes : sessions, isolation des favoris, fusion à la connexion, fusions concurrentes en PostgreSQL ;
- côté frontend : les règles du mot de passe et l'envoi des favoris visiteurs.

Les tests PostgreSQL utilisent une base dédiée (`TEST_DB_*`). Ils tournent en CI et sont
ignorés en local si `TEST_DB_PASSWORD` est absent. La CI GitHub Actions lance lint, tests et
build sur chaque PR vers `main`, puis publie les images sur GHCR à chaque push sur `main`.

---

<a id="scenes-coupees"></a>

## ✂️ Scènes coupées (limites de la V1)

Ce qui n'a pas survécu au montage, et qui fera peut-être une suite :

- **Pas de streaming** : la réponse s'affiche une fois tous les résultats validés.
- **Une seule page TMDB** : au plus vingt candidats examinés par recherche.
- **« Similaire à… » + plateforme, société ou mot-clé obligatoire** : le recoupement se fait avec
  la première page de découverte et peut manquer un film pourtant valide.
- **Préférences** : conservées dans l'intention, mais le classement s'appuie surtout sur l'ordre
  TMDB et les tris explicites. Elles ne deviennent jamais des exclusions silencieuses.
- **IMDb** : une note absente exclut le film quand une contrainte IMDb est obligatoire. OMDb a
  un quota et ne connaît pas tous les titres.
- **Similarité** : `get_similar` peut être bruité. Le pipeline essaie d'abord
  `get_movie_recommendations`.
- **Comptes** : pas de récupération de mot de passe ni de vérification d'identité externe.
- **Déploiement** : la configuration Docker vise les tests locaux. Un hébergement public
  demande HTTPS (`AUTH_COOKIE_SECURE=true`), un compte PostgreSQL aux droits limités et une
  stratégie de sauvegarde.

---

<div align="center">

## 🎞️ Générique de fin

Projet réalisé dans le cadre du module **Méthodes agiles** (ING2).

Données films : [TMDB](https://www.themoviedb.org/) · Notes : [OMDb](https://www.omdbapi.com/) ·
Disponibilités : JustWatch via TMDB · Pont MCP : [`Grinv/tmdb-mcp`](https://github.com/Grinv/tmdb-mcp)

<sub>Ce produit utilise l'API TMDB mais n'est ni approuvé ni certifié par TMDB.</sub>

**Aucun film n'a été inventé pendant le tournage.** 🎬

</div>
