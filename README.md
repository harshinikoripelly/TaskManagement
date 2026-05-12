# task-management-api

Spring Boot REST API for the task-management case study: task CRUD, `PATCH` to mark complete, validation, structured errors, and HTTP Basic auth (bonus). **Java 17+**, **Spring Boot 4**. Maven: `com.taskmanagement:task-management-api`.

Tasks are stored **in memory**; restarting the JVM clears data.

## Requirements

- JDK 17 or newer (tested on 21)
- First `./mvnw` run downloads dependencies

## Run

```bash
./mvnw spring-boot:run
```

- **Port:** `server.port` in `src/main/resources/application.properties` (this repo uses **8081**).
- **Auth:** HTTP Basic on all routes except Spring’s `/error`. Defaults in the same file:

  | Property | Default in repo |
  |----------|-----------------|
  | `spring.security.user.name` | `user` |
  | `spring.security.user.password` | `user` |

  Change those for anything beyond local demo use.

## API

Base URL: `http://localhost:<port>` (e.g. `http://localhost:8081`).  
Send `Authorization: Basic …` on every request below. For JSON bodies use `Content-Type: application/json`.

**Task `status` values:** `pending`, `in_progress`, `completed`

| Method | Path | Notes |
|--------|------|--------|
| `GET` | `/tasks` | List tasks |
| `GET` | `/tasks/{id}` | Get one |
| `POST` | `/tasks` | Create → `201` + `Location: /tasks/{id}` |
| `PUT` | `/tasks/{id}` | Update title, description, due date, status |
| `DELETE` | `/tasks/{id}` | Delete → `204` |
| `PATCH` | `/tasks/{id}/complete` | Sets status to `completed`; no body |

**Create body (JSON):** `title` required; `description`, `due_date` (`YYYY-MM-DD`), `status` optional (default `pending`).  
**Update body (JSON):** `title`, `description`, `due_date`, `status` (`status` required).

Wire names use underscores where needed (`due_date`, `created_at`, `updated_at`); see `com.taskmanagement.api.model`.

### Example curls

Replace `user:user` if you changed credentials.

```bash
curl -sS -u user:user -H 'Content-Type: application/json' \
  -d '{"title":"Write README","description":"Case study","due_date":"2026-05-15","status":"pending"}' \
  http://localhost:8081/tasks
```

```bash
curl -sS -u user:user -X PATCH http://localhost:8081/tasks/1/complete
```

```bash
curl -sS -u user:user -H 'Content-Type: application/json' \
  -d '{"title":""}' http://localhost:8081/tasks
```

```bash
curl -i -sS -u user:user http://localhost:8081/tasks/999
```

## Tests

```bash
./mvnw test
```

`TaskServiceTest` covers mark-complete and not-found; `TaskManagementApplicationTests` loads the context.

## Build JAR

```bash
./mvnw package
```

Runnable JAR: `target/task-management-api-0.0.1-SNAPSHOT.jar` (version from `pom.xml`).

## Design notes

See [DESIGN.md](DESIGN.md).

## Before you push to Git

- `.gitignore` already excludes `target/`, IDE files, etc.
- If the repo is **public**, treat `application.properties` credentials as **demo only** and rotate them for anything real (or move secrets to env vars / a non-committed profile).

### Initialise and push

```bash
cd /path/to/task-management
git init
git branch -M main
git add .
git commit -m "Initial commit: task management API"
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

Use your real remote URL (HTTPS or SSH).
