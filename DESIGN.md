# Design / assumptions

Short notes for reviewers — what the structure is and what I’d revisit in a real product.

## Package layout

| Package | Role |
|---------|------|
| `controller` | `TaskController` — HTTP mapping, status codes, delegates to service |
| `service` | `TaskService` — rules, timestamps, completion behaviour |
| `repository` | `TaskRepository` + `InMemoryTaskRepository` — storage abstraction |
| `domain` | `Task`, `TaskStatus` — core entity / enum |
| `model` | `CreateTaskRequest`, `UpdateTaskRequest`, `TaskResponse` — JSON + Bean Validation (JavaBeans) |
| `exception` | `GlobalExceptionHandler`, `TaskNotFoundException` — consistent API errors |
| `config` | `SecurityConfig` — Basic auth, stateless session, CSRF off for JSON API |

Flow: **controller → service → repository**; models are only on the HTTP boundary.

## Storage

Case study allowed in-memory or file storage. Implemented a `ConcurrentHashMap` plus `AtomicLong` ids: simple, thread-safe enough for concurrent requests, no persistence across restarts.

## HTTP semantics

- **POST /tasks** — `201 Created`, body is the created task, `Location` header is a relative `/tasks/{id}` (`URI.create`).
- **PUT /tasks/{id}** — updates title, description, due date, and status together. Null/missing description is normalised to `""` on create and update so the API does not oscillate between `null` and empty string.
- **PATCH /tasks/{id}/complete** — sets status to `completed` and updates `updated_at` only for that transition.
- **DELETE /tasks/{id}** — `204 No Content` on success.

## Validation and errors

Jakarta Bean Validation on request models. `GlobalExceptionHandler` maps validation failures and bad path types to **400** (`ProblemDetail`), unknown tasks to **404**.

## JSON field names

The brief used snake_case for some fields (`due_date`, `created_at`, `updated_at`). Those use `@JsonProperty` on the model classes instead of a global Jackson naming strategy, so only the public API types are pinned to the contract.

## Auth

HTTP Basic, stateless sessions, CSRF disabled — typical for a stateless JSON demo. Credentials live in `application.properties`; fine for local runs and a private exercise repo, not for production identity.

## Assumptions

- Numeric server-generated `id` only.
- `due_date` optional on create.
- Omitting `status` on create defaults to `pending`.

Behaviour changes belong mainly in `TaskService` (and validation annotations on the model classes if the rules change).
