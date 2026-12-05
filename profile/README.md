# Lahga (`lahga-AI`)

**An offline-first, science-grounded language learning platform** combining rapid vocabulary & grammar capture, FSRS spaced repetition, multilingual text retrieval, contextual practice, and speech pronunciation feedback.

---

## Core Capabilities

- **Isolated Language Spaces** — Separate workspaces per target language with customizable CEFR level, daily review limits, and time budgets.
- **Fast Capture & Searchable Library** — Save words, expressions, and grammar patterns in seconds with duplicate detection, examples, and collections.
- **FSRS Daily Review & Backlog Recovery** — Evidence-based spaced repetition scheduling with offline review queues and catch-up planning.
- **Offline-First & Multilingual by Design** — Full LTR and RTL support, local-first caching with idempotent sync, and `04:00` local day-boundary awareness.
- **Practice & Speech Intelligence** — Guided writing, reading, listening, dialogue, and pronunciation feedback backed by deterministic contracts.

---

## Architecture & Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Mobile Client** | Flutter, Dart 3, Cubit (`flutter_bloc`), GetIt, Dio, Hive, `flutter_secure_storage` |
| **Backend API** | Node.js 24 LTS, Express 5, Prisma 7, PostgreSQL 17, Zod, Pino, JWT + 6-digit OTP |
| **AI & Algorithm Engine** | Python 3.12 (FastAPI), C++20 (`nanobind` kernels), ONNX Runtime |
| **Infrastructure & CI** | Docker Compose, PostgreSQL 17, Redis, Prometheus, k6, GitHub Actions (pinned SHAs) |

---

## Repositories

| Repository | Visibility | Purpose |
| :--- | :--- | :--- |
| `lahga-AI/mobile` | Private | Flutter mobile application (iOS & Android) |
| `lahga-AI/backend` | Private | Node.js + Express + Prisma modular monolith API |
| `lahga-AI/infrastructure` | Private | Docker Compose topology, Postgres init, monitoring, deployment & rollback scripts |
| `lahga-AI/documentation` | Private | Architecture docs, ADRs, API/data contracts, security model, and runbooks |
| `lahga-AI/.github` | Public | Organization profile, community health defaults, and reusable CI/CD workflows |

---

## Engineering Standards & Security

- See [CONTRIBUTING.md](../CONTRIBUTING.md) for branching, pull request, and verification guidelines.
- See [SECURITY.md](../SECURITY.md) for responsible vulnerability reporting.
