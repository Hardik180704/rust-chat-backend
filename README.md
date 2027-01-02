<p align="center">
  <img src="assets/rust-logo.png" width="120" alt="Rust logo" />&nbsp;&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/axum-logo-white.svg" />
    <img src="assets/axum-logo-black.svg" height="110" alt="Axum logo" />
  </picture>
</p>

<div align="center">

# axum-server

</div>

A lightweight **Task Management REST API** built with [Axum](https://github.com/tokio-rs/axum) — Rust's fast, ergonomic web framework from the Tokio ecosystem.

Data is held **in-memory** (no database required), making this a clean, zero-dependency example of structuring a production-style Axum service: routing, state sharing, JSON extraction, and proper HTTP status codes.

## Features

- ⚡ **Axum 0.8** on top of **Tokio** for async I/O
- 🔀 Full **CRUD** for tasks (create, list, fetch, update, delete)
- 🌍 Shared application state via `Arc<Mutex<...>>` with Axum's typed `State` extractor
- 🧾 Serde-based JSON serialization / deserialization
- ✅ Correct REST semantics — `201 Created`, `404 Not Found`, `204 No Content`
- 🩺 Built-in `/health` endpoint for readiness checks
- 📦 No database needed — state lives in memory and resets on restart

## API Overview

Base URL: `http://localhost:3000`

| Method   | Path          | Description                     | Success Response     |
|----------|---------------|---------------------------------|----------------------|
| `GET`    | `/health`     | Health check                    | `200 OK` — `"ok"`    |
| `GET`    | `/tasks`      | List all tasks                  | `200 OK` — array     |
| `POST`   | `/tasks`      | Create a new task               | `201 Created`        |
| `GET`    | `/tasks/{id}` | Fetch a single task by id       | `200 OK` / `404`     |
| `PATCH`  | `/tasks/{id}` | Update title and/or done flag   | `200 OK` / `404`     |
| `DELETE` | `/tasks/{id}` | Delete a task                   | `204 No Content` / `404` |

## Getting Started

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) 1.85+ (edition 2024)
  ```bash
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  ```

### Install, Build & Run

```bash
# Clone the repository
git clone https://github.com/Hardik180704/axum-server.git
cd axum-server

# Build in release mode (optional)
cargo build --release

# Run the server
cargo run
```

The server starts on **`0.0.0.0:3000`** and pre-seeds three example tasks.

### Verify it works

```bash
curl http://localhost:3000/health
# ok

curl http://localhost:3000/tasks | jq
```

## API Reference

### 1. Create a task

`POST /tasks`

```bash
curl -X POST http://localhost:3000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Ship the release"}'
```

Response — `201 Created`:

```json
{
  "id": 4,
  "title": "Ship the release",
  "done": false
}
```

### 2. List all tasks

`GET /tasks`

```bash
curl http://localhost:3000/tasks
```

```json
[
  { "id": 1, "title": "Learn Axum", "done": false },
  { "id": 2, "title": "Write a script", "done": false },
  { "id": 3, "title": "Record a video", "done": false }
]
```

### 3. Fetch one task

`GET /tasks/{id}`

```bash
curl http://localhost:3000/tasks/2
```

- `200 OK` with the task JSON, or `404 Not Found` when the id does not exist.

### 4. Update a task (partial)

`PATCH /tasks/{id}` — both fields are optional; only provided fields change.

```bash
curl -X PATCH http://localhost:3000/tasks/2 \
  -H "Content-Type: application/json" \
  -d '{"done": true, "title": "Write a script (v2)"}'
```

```json
{
  "id": 2,
  "title": "Write a script (v2)",
  "done": true
}
```

### 5. Delete a task

`DELETE /tasks/{id}`

```bash
curl -X DELETE http://localhost:3000/tasks/3 -i
```

- `204 No Content` on success, `404 Not Found` when the id does not exist.

### 6. Health check

`GET /health` → `200 OK` with body `"ok"`.

## Project Structure

```
.
├── Cargo.toml           # Package manifest and dependencies
├── Cargo.lock           # Pinned dependency versions
├── .gitignore           # Ignores target/ and IDE folders
└── src/
    ├── main.rs          # Entry point — binds 0.0.0.0:3000 and serves the app
    ├── routes.rs        # Router definition + /health handler
    ├── state.rs         # AppState: shared task store + id counter
    ├── models.rs        # Task, CreateTask, UpdateTask DTOs
    └── handlers/
        ├── mod.rs       # Handler module root
        └── tasks.rs     # CRUD handlers for /tasks
```

## Architectural Notes

- **State sharing** — `AppState` wraps a task list and an auto-increment id counter in `Arc<Mutex<T>>`. Because `AppState` is `Clone`, Axum hands every handler an owned handle; the `Arc` keeps the underlying data shared across worker threads.
- **Typed extraction** — handlers take `State<AppState>`, `Path<u32>`, and `Json<T>` extractors. Axum rejects malformed requests automatically (e.g. `400` for invalid JSON).
- **Error handling** — handlers return `Result<Json<Task>, StatusCode>`, so a missing task maps cleanly to `404` instead of panicking.
- **In-memory storage** — data is intentionally not persisted; a restart restores the seed tasks. Swapping `Vec<Task>` for a real database means replacing the `Arc<Mutex<...>>` fields with a connection pool (e.g. `sqlx`) while keeping the surrounding structure unchanged.

## Dependencies

| Crate   | Why it's here                                    |
|---------|--------------------------------------------------|
| `axum`  | HTTP router, extractors, JSON responses          |
| `tokio` | Async runtime and TCP listener (`features=all`)  |
| `serde` | `Serialize` / `Deserialize` derives for JSON DTOs|

## Roadmap Ideas

- [ ] Persist to SQLite/Postgres via `sqlx` or `sea-orm`
- [ ] Pagination + filtering on `GET /tasks`
- [ ] Request validation with `validator`
- [ ] Structured tracing with `tracing` + `tower-http`
- [ ] Integration tests with `tower::ServiceExt`

## License

MIT — free to use, modify, and distribute.
