# MovieApp

A web application that lets users build **public or private lists of watched movies**, rate them, comment on them, and follow other users' lists. The system is built on top of two NoSQL databases:

- **Neo4j** (graph database) stores users, movies, people (actors/directors) and all the relationships between them, and powers the recommendation logic based on genres, actors and ratings.
- **Redis** stores ratings and comments, and is used with a **Streams / publish-subscribe** model to deliver notifications about new movies added to lists that a user follows.

Private lists get recommendations based on the most popular movies, while public lists feed the average rating calculation and expose their comments.

---

## Table of contents

- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Data model](#data-model)
  - [Neo4j graph](#neo4j-graph)
  - [Redis](#redis)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Running the backend](#running-the-backend)
- [Running the frontend](#running-the-frontend)
- [API reference](#api-reference)
- [Features](#features)
- [Project structure](#project-structure)

---

## Architecture

The solution is split into two independent parts with no build step between them:

```
Frontend (vanilla JS, ES modules)  ---HTTP/JSON--->  Backend (ASP.NET Core Web API)
        served on :5500                                    https://localhost:5001
                                                                  |
                                            +---------------------+---------------------+
                                            |                                           |
                                        Neo4j (Bolt)                                Redis (RESP)
                                     graph / relationships                     ratings, comments,
                                     recommendations                           notification streams
```

- The **backend** exposes a REST API (also documented through Swagger) and is the only component that talks to Neo4j and Redis.
- The **frontend** is a plain HTML/CSS/JavaScript single page app (no framework, no bundler). It renders the UI by creating DOM elements directly and calls the backend with `fetch`.

---

## Tech stack

| Layer      | Technology                                                                 |
| ---------- | -------------------------------------------------------------------------- |
| Backend    | C# / .NET 8 (`net8.0`), ASP.NET Core Web API                               |
| Graph DB   | Neo4j (via `Neo4jClient` + `Neo4j.Driver`)                                  |
| Cache / DB | Redis (via `StackExchange.Redis` and `NRedisStack`)                         |
| API docs   | Swagger / Swashbuckle                                                       |
| Frontend   | Vanilla JavaScript (ES modules), HTML, CSS, Font Awesome                    |

Key NuGet packages (`Backend/HR.csproj`):

- `Neo4jClient` – Cypher query builder over the Bolt protocol.
- `StackExchange.Redis` – core Redis client.
- `NRedisStack` – Redis Stack features.
- `Swashbuckle.AspNetCore` – Swagger UI.

---

## Data model

### Neo4j graph

**Nodes**

| Label    | Properties                                                                                       |
| -------- | ------------------------------------------------------------------------------------------------ |
| `User`   | `id` (uuid), `KorisnickoIme`, `Mejl`                                                             |
| `Movie`  | `id` (uuid), `Naslov`, `GodinaIzlaska`, `Zanr`, `ProsecnaOcena`, `Kategorija`, `SlikaURL`        |
| `Person` | `id` (uuid), `Ime`, `Prezime`, `GodinaRodjenja`                                                  |

**Relationships**

| Relationship   | Direction                          | Properties                                         |
| -------------- | ---------------------------------- | -------------------------------------------------- |
| `GLEDAO`       | `(User)-[:GLEDAO]->(Movie)`        | `id`, `Status`, `DatumPromeneStatusa`              |
| `SVIDJA_MU_SE` | `(User)-[:SVIDJA_MU_SE]->(Movie)`  | `id`, `javna` (public flag)                        |
| `PRATI`        | `(User)-[:PRATI]->(User)`          | `id`                                               |
| `GLUMI_U`      | `(Person)-[:GLUMI_U]->(Movie)`     | `id`, `imeLika` (character name)                   |
| `REZIRAO`      | `(Person)-[:REZIRAO]->(Movie)`     | `id`                                               |

`GLEDAO.Status` describes the watch status (e.g. *finished*, *currently watching*, *gave up*, *plan to watch*).

### Redis

| Purpose            | Key / stream pattern                    | Type          | Notes                                                                 |
| ------------------ | --------------------------------------- | ------------- | --------------------------------------------------------------------- |
| Ratings            | `ocena:{userId}:{movieId}`              | List          | Each user's ratings for a movie; average recomputed on write.         |
| Last rating        | `ocena:{userId}:{movieId}_last`         | String        | Fast lookup of the rating a user entered.                            |
| Comments           | `film:{movieId}:user:{userId}`          | String (JSON) | One comment per user per movie (serialized `Komentar`).              |
| Comment id counter | `commentIdCounter`                      | Counter       | Monotonic id source for comments (`INCR`).                           |
| Notification reads | `user:{userId}:streams`                 | Hash          | Maps a followed user's stream name to the last read entry id.        |
| Notifications      | `{KorisnickoIme}`                       | Stream        | A stream per user; new public-list movies are appended as messages.  |

When a user with a **public** list adds a movie, a message is appended to that user's Redis stream. Followers read their streams and receive the new entries as inbox messages.

---

## Prerequisites

- **.NET 8 SDK**
- A reachable **Neo4j** instance (Aura or self-hosted) with the **APOC** plugin enabled — the code uses `apoc.create.uuid()`.
- A reachable **Redis** instance (Redis Cloud / Redis Stack / local).
- A static file server for the frontend (the CORS policy is bound to port `5500`, e.g. VS Code *Live Server*).

---

## Configuration

Backend configuration (CORS origins, ports) lives in `Backend/appsettings.json`, `Backend/appsettings.Development.json` and `Backend/Properties/launchSettings.json`.

> **Note:** the Redis and Neo4j endpoints and passwords are currently hard-coded in `Backend/Startup.cs`. See the *Known issues* section below — these should be moved to configuration / environment variables / user secrets before this is shared or deployed.

---

## Running the backend

```powershell
cd Backend
dotnet restore
dotnet run
```

The API starts at `https://localhost:5001` (and `http://localhost:5000`). Swagger UI is available in the Development environment at:

```
https://localhost:5001/swagger
```

---

## Running the frontend

The frontend is static and has no build step. Serve the `Frontend` folder over HTTP (opening `index.html` directly with `file://` will break ES module imports and CORS). For example, with the VS Code *Live Server* extension the app is served at:

```
http://localhost:5500
```

This origin is whitelisted in the backend CORS policy. When the page loads, `main.js` renders the login/registration form; after logging in, `App.js` builds the main application shell.

---

## API reference

All endpoints return JSON. Routes use the controller name; note that the rating and comment controllers are additionally prefixed with `api/`.

### Film — `/Film`

| Method   | Route                                   | Description                                                        |
| -------- | --------------------------------------- | ------------------------------------------------------------------ |
| `POST`   | `/Film`                                 | Add a movie (requires matching cover image under `Images/MovieCover`). |
| `DELETE` | `/Film/del-by-id/{id}`                  | Delete a movie by id.                                              |
| `DELETE` | `/Film/del-by-title/{naslov}`           | Delete a movie by title.                                           |
| `PATCH`  | `/Film/{id}/{novaOcena}`                | Update a movie's average rating.                                   |
| `GET`    | `/Film/{id}`                            | Get a movie by id.                                                 |
| `GET`    | `/Film/by-title/{naslov}`               | Get a movie by title.                                              |
| `GET`    | `/Film/get-image/{fileName}/{year}`     | Serve a movie cover image from `Images/MovieCover`.                |
| `GET`    | `/Film/cast/{id}`                       | Get the cast (people) of a movie.                                  |
| `GET`    | `/Film/all?page=&size=`                 | Paginated list of all movies.                                      |
| `GET`    | `/Film/bestRated/{limit}`               | Top-rated movies.                                                  |
| `GET`    | `/Film/recommendations?korisnikID=&page=&size=` | Movie recommendations for a user (genre + actor based).     |
| `GET`    | `/Film/autocomplete/{query}`            | Title autocomplete (min. 2 characters).                            |

### User — `/User`

| Method   | Route                            | Description                                              |
| -------- | -------------------------------- | -------------------------------------------------------- |
| `POST`   | `/User`                          | Register a new user.                                     |
| `PUT`    | `/User`                          | Update a user (email).                                   |
| `GET`    | `/User/{id}`                     | Get a user by id.                                        |
| `GET`    | `/User/by-username/{username}`   | Get a user by username **and pending inbox messages**.   |
| `DELETE` | `/User/{id}`                     | Delete a user.                                           |
| `GET`    | `/User/liked/{id}`               | Movies a user liked (`SVIDJA_MU_SE`).                    |
| `GET`    | `/User/follow/{id}`              | Users a given user follows (`PRATI`).                    |

### Gledao — `/Gledao` (watched movies)

| Method   | Route                                             | Description                                    |
| -------- | ------------------------------------------------- | ---------------------------------------------- |
| `POST`   | `/Gledao/create`                                  | Mark a movie as watched with a status.         |
| `PATCH`  | `/Gledao/update`                                  | Update the watch status.                       |
| `DELETE` | `/Gledao?korisnikID=&filmID=`                     | Remove the watched relationship.               |
| `GET`    | `/Gledao/{korisnikID}`                            | All watched movies for a user.                 |
| `GET`    | `/Gledao/proveri/{korisnikID}/{filmID}`           | Check whether a user has watched a movie.      |
| `GET`    | `/Gledao/{korisnikID}/{statusFilma}`              | Watched movies filtered by status.             |
| `GET`    | `/Gledao/filter?...`                              | Filter/sort watched movies (year, rating, genre, status, sort). |

### SvidjaMuSe — `/SvidjaMuSe` (liked/public list)

| Method   | Route                                                | Description                              |
| -------- | ---------------------------------------------------- | ---------------------------------------- |
| `POST`   | `/SvidjaMuSe/svidjaMuSe`                             | Add a movie to the user's liked list.    |
| `DELETE` | `/SvidjaMuSe?korisnikID=&filmID=`                    | Remove a movie from the liked list.      |
| `GET`    | `/SvidjaMuSe/{korisnikID}`                           | All liked movies for a user.             |
| `GET`    | `/SvidjaMuSe/{korisnikID}/{filmID}`                  | Check whether a user liked a movie.      |
| `PUT`    | `/SvidjaMuSe/UpdateJavna`                            | Set the public flag (body).              |
| `PUT`    | `/SvidjaMuSe/UpdateJavna2/{korisnikID}/{filmID}/{javna}` | Set the public flag (route).         |

### PratiListu — `/PratiListu` (following lists)

| Method   | Route                                           | Description                                              |
| -------- | ----------------------------------------------- | -------------------------------------------------------- |
| `POST`   | `/PratiListu`                                   | Follow another user's list.                              |
| `DELETE` | `/PratiListu`                                   | Unfollow (body with source/target ids).                  |
| `GET`    | `/PratiListu/{korisnikID}`                      | Users a given user follows.                              |
| `GET`    | `/PratiListu/followed-list/{korisnikID}?page=&pageSize=` | Movies of the followed (public) lists, paginated. |
| `GET`    | `/PratiListu/recommended-lists?korisnikID=&page=&size=`  | Recommended lists based on similar users.        |

### Person — `/Person`

| Method   | Route              | Description                       |
| -------- | ------------------ | --------------------------------- |
| `POST`   | `/Person`          | Create a person.                  |
| `PUT`    | `/Person`          | Update a person.                  |
| `GET`    | `/Person/{id}`     | Get a person by id.               |
| `DELETE` | `/Person/{id}`     | Delete a person.                  |
| `GET`    | `/Person/uloge/{id}` | Movies a person acted in.       |

### Glumi_U — `/Glumi_U` (acted-in relationships)

| Method   | Route                          | Description                    |
| -------- | ------------------------------ | ------------------------------ |
| `POST`   | `/Glumi_U`                     | Add a `GLUMI_U` relationship.  |
| `DELETE` | `/Glumi_U/del-by-id/{id}`      | Delete a relationship by id.   |
| `GET`    | `/Glumi_U/{id}`                | Get a relationship by id.      |

### Rezirao — `/Rezirao` (directed relationships)

| Method   | Route                        | Description                    |
| -------- | ---------------------------- | ------------------------------ |
| `POST`   | `/Rezirao`                   | Add a `REZIRAO` relationship.  |
| `DELETE` | `/Rezirao/del-by-id/{id}`    | Delete a relationship by id.   |
| `GET`    | `/Rezirao/{id}`              | Get a relationship by id.      |

### Image — `/Image`

| Method   | Route             | Description                                              |
| -------- | ----------------- | -------------------------------------------------------- |
| `POST`   | `/Image/upload`   | Upload a movie cover (`multipart/form-data`: `imageFile`, `movieId`). |

### Ocena — `/api/Ocena` (ratings, Redis)

| Method   | Route                                     | Description                          |
| -------- | ----------------------------------------- | ------------------------------------ |
| `POST`   | `/api/Ocena/createOcena`                  | Submit a rating (1–10).              |
| `GET`    | `/api/Ocena/prosecnaOcena/{movieId}`      | Average rating for a movie.          |
| `GET`    | `/api/Ocena/getUnetaOcena/{userId}/{movieId}` | Rating a user entered for a movie. |
| `DELETE` | `/api/Ocena/deleteAllOcene/{movieId}`     | Delete all ratings for a movie.      |

### Komentar — `/api/Komentar` (comments, Redis)

| Method   | Route                                            | Description                        |
| -------- | ------------------------------------------------ | ---------------------------------- |
| `POST`   | `/api/Komentar/createComment`                    | Create/update a comment.           |
| `GET`    | `/api/Komentar/getKomentariFilma/{idFilma}`      | All comments for a movie.          |
| `DELETE` | `/api/Komentar/deleteComment/{userId}/{movieId}` | Delete a user's comment.           |

---

## Features

- Login / registration by username (see *Known issues* regarding authentication).
- Browse all movies with pagination, sorting and search autocomplete.
- Recommended movies based on the user's favourite genres and actors.
- Recommended lists based on similar users ("users who liked the same genres").
- Personal watched-movie list with watch status and filtering/sorting.
- Like movies and toggle whether a list is public or private.
- Follow other users and get an inbox of notifications when they add public movies.
- Rate movies (1–10) and comment on them.
- Followed lists view showing movies from public lists the user follows.

---

## Known issues / limitations

This is a learning project (advanced databases), and a few things are intentionally simplified or still rough:

- **Credentials are hard-coded** in `Backend/Startup.cs` (Redis and Neo4j endpoints/passwords). Move them to `appsettings.*`, environment variables or user secrets.
- **No real authentication/authorization**: logging in only looks a user up by username, so anyone can act as any user. There is no password, token or session.
- **Inconsistent route prefixes**: most controllers use `[controller]` (e.g. `/Film`), while `OcenaController` and `KomentarController` use `api/[controller]` (e.g. `/api/Ocena`). The frontend mirrors this.
- **Inconsistent namespaces**: `UserController`, `Glumi_UController`, `ReziraoController` and `SvidjaMuSe` are declared outside the `HR.Controllers` namespace (global namespace). The file `SvidjaMuSeControler.cs` also has a typo in its name.
- **Image storage is split**: `ImageController` writes uploads to `wwwroot/images`, while `FilmController.GetImage` and `FilmController.AddFilm` read covers from `Images/MovieCover`. The `SlikaURL` set on upload is not the mechanism the frontend actually uses to load posters.
- **One comment per user per movie**: the comment key `film:{movieId}:user:{userId}` overwrites, so a user cannot post multiple comments on the same movie even though a comment id counter exists.
- **CORS is bound to port 5500** and the frontend hard-codes `https://localhost:5001` in ~28 places; neither is configurable.

---

## Project structure

```
NBP_MovieApp/
├── Backend/                     # ASP.NET Core Web API
│   ├── Controllers/             # API controllers (Film, User, Gledao, Ocena, ...)
│   ├── Models/                  # Plain models (Movie, User, Person, Gledao, ...)
│   ├── Images/MovieCover/       # Seed movie cover images
│   ├── Startup.cs               # DI, CORS, Neo4j + Redis setup
│   ├── Program.cs               # Host bootstrap
│   ├── appsettings.json         # App configuration
│   └── HR.csproj / HR.sln       # Project and solution files
└── Frontend/                    # Vanilla JS single page app
    ├── Funkcije/                # UI modules (App, Home, Movie, MovieInfo, ...)
    ├── index.html               # Entry point
    ├── main.js                  # Login/register bootstrap
    └── style.css                # Styles
```
