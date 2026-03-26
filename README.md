# Capstone Project: Task Management System

**Document purpose:** This is the official capstone brief. Complete the requirements below and submit according to your cohort’s instructions. The project is **industry-style but scoped for learning**: **React**, **Spring Boot**, **MySQL**, **Docker**, and **GitHub Actions**.

**Suggested duration:** **2 days** intensive (see [Timeline](#16-timeline-recommended)).

---

## Table of contents

1. [Problem statement](#1-problem-statement)
2. [Application overview](#2-application-overview)
3. [Tech stack](#3-tech-stack)
4. [Application architecture](#4-application-architecture)
5. [Core features](#5-core-features)
6. [Database design](#6-database-design)
7. [API design](#7-api-design)
8. [Frontend pages](#8-frontend-pages)
9. [Application flow](#9-application-flow)
10. [Non-functional expectations](#10-non-functional-expectations)
11. [Docker setup](#11-docker-setup)
12. [GitHub Actions (CI/CD)](#12-github-actions-cicd)
13. [Deliverables & submission](#13-deliverables--submission)
14. [Evaluation criteria](#14-evaluation-criteria)
15. [Bonus features (optional)](#15-bonus-features-optional)
16. [Timeline (recommended)](#16-timeline-recommended)
17. [Expected outcomes](#17-expected-outcomes)

---

## 1. Problem statement

Organizations need a simple way to **manage tasks, assign work, and track progress**. Small teams often use spreadsheets or chat, which leads to:

- Poor visibility into task status  
- No single place for tracking work  
- Unclear ownership and handoffs  
- Little or no history of changes

**Objective:** Build a **full-stack task management application** where users can:

- Create and manage tasks  
- Assign tasks to users  
- Track status: **To Do**, **In Progress**, **Done**  
- See tasks on a dashboard with useful filters  
- Support **Admin** vs **User** capabilities as described below

---

## 2. Application overview

### User roles


| Role      | Capabilities                                                                                               |
| --------- | ---------------------------------------------------------------------------------------------------------- |
| **Admin** | Manage users (list/create/deactivate or similar), view all tasks                                           |
| **User**  | Create tasks, update tasks **assigned to them** (and own drafts per your rules), collaborate per API rules |


**Baseline auth (required):** Implement **secure login** so not everyone can call your APIs. Acceptable approaches: **session-based (Spring Security)** or **JWT access token** returned at login. Passwords must be **hashed** (never store plain text).  

**Clarification:** “Role-based authorization” in [bonus](#15-bonus-features-optional) means **fine-grained** rules (e.g. method-security, refresh tokens, OAuth). The **baseline** still requires `ADMIN` vs `USER` checks on sensitive endpoints.

---

## 3. Tech stack


| Layer        | Technology                                                                                 |
| ------------ | ------------------------------------------------------------------------------------------ |
| **Frontend** | React (prefer **Vite**), HTTP client (**Axios** or `fetch`), **Tailwind CSS** or plain CSS |
| **Backend**  | **Spring Boot**, REST, **JPA / Hibernate**                                                 |
| **Database** | **MySQL** 8.x                                                                              |
| **DevOps**   | **Docker** (Dockerfile + **Compose**), **GitHub Actions** CI                               |


---

## 4. Application architecture

TeamFlow Lite follows a **classic three-tier, client–server** layout: a **single-page application (SPA)** in the browser talks to a **Spring Boot** backend over **HTTP/JSON**, and the backend persists data in **MySQL** via **JPA/Hibernate**.

### Logical layers (backend)

Typical Spring layering (names may vary; stay consistent in your repo):


| Layer                 | Responsibility                                                                                               |
| --------------------- | ------------------------------------------------------------------------------------------------------------ |
| **API (controllers)** | HTTP routes, request/response DTOs, status codes, input validation hooks                                     |
| **Service**           | Business rules (who may assign tasks, status transitions, admin-only operations)                             |
| **Persistence**       | JPA entities, repositories, transactions                                                                     |
| **Security**          | Authentication (session or JWT) and authorization (`ADMIN` vs `USER`) applied before controllers or services |


The **React** app holds **UI state**, calls REST endpoints with **Axios/fetch**, and stores the **session cookie** or **Bearer token** (depending on your auth choice) for authenticated requests.

### Runtime topology (Docker)

When you use **Docker Compose**, three cooperating processes are common: **frontend** container (static assets + dev server or preview), **backend** container (JVM + Spring Boot), and **db** container (MySQL). The browser only reaches the frontend URL and the backend URL you expose; the app server connects to MySQL on the **internal Docker network** using the Compose service name (e.g. `db:3306`), not `localhost` from inside the backend container.

### Request flow (typical)

1. User action in React (e.g. filter tasks).
2. HTTP request to Spring Boot `GET /api/tasks?...` with credentials or `Authorization` header.
3. Security filter authenticates and enforces role rules.
4. Controller → service → repository → MySQL.
5. JSON response mapped to UI state and re-render.

### Architecture diagram (reference)

```mermaid
flowchart LR
  subgraph browser [Browser]
    SPA[React SPA]
  end
  subgraph backend [Spring Boot container]
    REST[REST API]
    SVC[Services]
    REPO[JPA Repositories]
    REST --> SVC
    SVC --> REPO
  end
  DB[(MySQL)]
  SPA -->|JSON over HTTP| REST
  REPO -->|JDBC| DB
```



**CI note:** **GitHub Actions** builds and tests **outside** this runtime: it runs Maven/Gradle and `npm run build`, and may build Docker images to prove they still compile—it does not replace Compose for local integration testing.

---

## 5. Core features

### User management

- Register user (or admin-only user creation—choose one approach and document it)  
- Login  
- List users (**Admin**)

### Task management

- Create, update, delete task (define who may delete—document your rule)  
- Assign task to a user  
- Update task status  
- Track **created by** and **assigned to**

### Dashboard

- List tasks with filters: **status**, **assigned user** (combine filters if possible)  
- Clear empty/loading/error states in the UI

---

## 6. Database design

### Users

```text
id (PK)
name
email (unique)
password_hash
role (ADMIN | USER)
created_at
```

### Tasks

```text
id (PK)
title
description (optional but recommended)
status (TODO | IN_PROGRESS | DONE)
assigned_to (FK → users.id, nullable if you allow unassigned)
created_by (FK → users.id)
created_at
updated_at
```

You may add columns (e.g. `priority`, `due_date`) if you document them. Include a simple **ERD diagram** (image or Mermaid) in your project README.

---

## 7. API design

### Auth

- `POST /api/auth/register` (if self-registration is allowed)  
- `POST /api/auth/login`

### Users

- `GET /api/users` (**Admin**)  
- `GET /api/users/{id}` (as appropriate for your app)

### Tasks

- `POST /api/tasks`  
- `GET /api/tasks`  
- `GET /api/tasks/{id}`  
- `PUT /api/tasks/{id}` or `PATCH` for partial updates  
- `DELETE /api/tasks/{id}`

### Query parameters (examples)

- `GET /api/tasks?status=TODO`  
- `GET /api/tasks?assignedTo=1`

### API conventions (required)

- Use **consistent JSON** field naming (`camelCase` or `snake_case`—pick one).  
- Return appropriate **HTTP status codes** (400 validation, 401/403 auth, 404 not found, 500 unexpected).  
- Validation errors: return a **structured body** (e.g. field → message list).  
- Document **OpenAPI/Swagger** (bonus points in code quality; strongly recommended).

Ensure **CORS** is configured so the React app can call the API during local dev and in Docker.

---

## 8. Frontend pages

1. **Login**
2. **Register** (if applicable)
3. **Dashboard** (list + filters)
4. **Create / edit task**
5. **User management** (Admin)

**UI building blocks:** layout/navbar, task table or cards, filter controls, forms with validation feedback.

---

## 9. Application flow

1. User logs in.
2. Dashboard loads tasks (with auth token or session cookie as implemented).
3. User creates a task and optionally assigns it.
4. Assignee updates status.
5. Admin monitors users and all tasks.

---

## 10. Non-functional expectations

- **Input validation** on backend and basic form validation on frontend.  
- **Meaningful errors** surfaced to the user (not only `console.log`).  
- **No secrets in Git**; use env vars / Spring profiles / Compose secrets for DB passwords.  
- **README** in your repo: how to run locally, how to run with Docker, test user instructions.  
- **Reasonable code structure** (packages/layers or feature folders—stay consistent).

---

## 11. Docker setup

Align **ports** with how you run the frontend: Vite **dev** defaults to `5173`; Vite **preview** (serving the production build) defaults to `4173`. If your Dockerfile uses `npm run preview`, map **4173** unless you override the port in the command.

### Backend Dockerfile (example)

Prefer a maintained base image, e.g. **Eclipse Temurin**:

```dockerfile
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build the JAR with your usual Maven/Gradle step before `docker build` (see CI below).

### Frontend Dockerfile (example — production build + preview)

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY package*.json ./
RUN npm ci --omit=dev
EXPOSE 4173
CMD ["npx", "vite", "preview", "--host", "0.0.0.0", "--port", "4173"]
```

*Alternative for a learning-only stack:* single-stage image running `npm run dev` with `5173` exposed—document clearly if you choose this.

### Docker Compose (example)

```yaml
services:
  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-change-me}
      MYSQL_DATABASE: taskdb
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/taskdb
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: ${MYSQL_ROOT_PASSWORD:-change-me}
    depends_on:
      db:
        condition: service_healthy

  frontend:
    build: ./frontend
    ports:
      - "4173:4173"
    depends_on:
      - backend

volumes:
  mysql_data:
```

Adjust service names, env var names, and credentials to match your Spring configuration.

---

## 12. GitHub Actions (CI/CD)

Run on push to `main` (and optionally on pull requests). Install explicit **Java** and **Node** versions so builds are reproducible.

Example `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
          cache: maven

      - name: Build backend
        working-directory: backend
        run: mvn -B clean verify

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Build frontend
        working-directory: frontend
        run: |
          npm ci
          npm run build

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build Docker images
        run: |
          docker build -t teamflow-backend ./backend
          docker build -t teamflow-frontend ./frontend
```

*If your repo uses Gradle, replace the Maven step with `./gradlew build`. If paths differ, adjust `working-directory`.*

---

## 13. Deliverables & submission

Include in your repository (unless your instructor specifies otherwise):


| Deliverable      | Notes                                                             |
| ---------------- | ----------------------------------------------------------------- |
| **Source code**  | Monorepo or separate `frontend` / `backend` folders—be consistent |
| **Root README**  | Setup, env vars, URLs, sample users, known limitations            |
| **Compose file** | One command to bring up app + DB                                  |
| **CI workflow**  | Passing build on GitHub Actions                                   |
| **Short demo**   | Screen recording or live demo checklist (per cohort rules)        |


**Definition of done (minimum):** All [core features](#5-core-features) work end-to-end; API and DB match your documented design; Docker Compose starts all services; CI is green.

---

## 14. Evaluation criteria


| Criteria                                                          | Weight |
| ----------------------------------------------------------------- | ------ |
| UI & UX (clarity, feedback, responsiveness basics)                | 20%    |
| Backend APIs (correctness, validation, errors, security baseline) | 20%    |
| Database design (schema, relationships, migrations if used)       | 15%    |
| Frontend–backend integration (auth, CORS, data flow)              | 15%    |
| Docker (Compose, networking, sensible images)                     | 15%    |
| CI/CD (automated build, reproducibility)                          | 10%    |
| Code quality & documentation                                      | 5%     |


**Total:** 100%

---

## 15. Bonus features (optional)

- Refresh tokens / OAuth2-style flows  
- Rich **RBAC** (method-level security, custom policies)  
- Pagination and sorting on task list  
- Full-text **search**  
- **Audit log** (who changed what)  
- Cloud deployment (AWS, Azure, etc.) with notes in README  

---

## 16. Timeline (recommended)

This schedule assumes **two full focused days** (e.g. capstone sprint or lab block). Adjust depth if your cohort spreads the same milestones over more calendar time.


| Day       | Focus                                                                                                                                                                                                  |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Day 1** | Domain model and MySQL schema; Spring Boot REST for users and tasks; **auth baseline** (login + protecting APIs); seed or register a test **Admin** user; optional: Postman/Swagger checks             |
| **Day 2** | React app: login, dashboard, task CRUD + filters, admin user list; **end-to-end** against the API; **Docker Compose** (app + DB); minimal **GitHub Actions** CI; root **README** with run instructions |


---

## 17. Expected outcomes

After completing this capstone you should be able to:

- Ship a **small but complete** full-stack product  
- Design and consume **REST APIs** with real auth and validation  
- Model data in **MySQL** and map it with **JPA**  
- **Containerize** services and coordinate them with **Compose**  
- Automate builds with **GitHub Actions**  
- Present your work clearly to peers or interviewers

Good luck—treat this as a portfolio piece and keep your README honest about what works and what you would improve next.