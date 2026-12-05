# CareCompass — Meshery Catalog Submission

## Project

**CareCompass: Cloud-Native Healthcare Application Infrastructure**

CareCompass is a patient-centered healthcare management platform intended to help pregnant individuals document symptoms and health information, recognize patterns over time, and communicate more effectively with healthcare providers. The application concept includes a daily dashboard, symptom journal, medication tracking, blood-pressure tracking, provider-facing reports, and an AI-assisted health information experience.

This submission focuses on the application's supporting service architecture and its representation in Meshery.

- **Project repository:** https://github.com/Ini-Quee/CareCompass
- **Primary source architecture:** [docker-compose.yml](https://github.com/Ini-Quee/CareCompass/blob/master/docker-compose.yml)
- **Application documentation:** [README.md](https://github.com/Ini-Quee/CareCompass/blob/master/README.md)

## Architecture summary

The current development architecture is organized around an API service, a relational database, a cache, and an optional database administration interface.

| Component | Technology / image | Purpose |
|---|---|---|
| API | Node.js / TypeScript application; built from `apps/api/Dockerfile` | Application API and backend logic |
| Database | PostgreSQL 15 Alpine | Persistent relational application data |
| Cache | Redis 7 Alpine | Cache and supporting in-memory data |
| Database administration | pgAdmin 4 | Optional browser-based database administration |

The repository README describes the wider application stack as React Native with Expo and TypeScript for mobile, NestJS/Express and TypeScript for the backend, PostgreSQL with Prisma ORM for data persistence, and Redis for caching.

## Service relationships and infrastructure

- The API connects to PostgreSQL using a database connection URL and to Redis using a Redis connection URL.
- The API is configured to wait for PostgreSQL and Redis health checks before starting in the Compose development configuration.
- PostgreSQL and Redis each use named persistent volumes so their data can survive container recreation.
- The services share a bridge network named `carecompass-network`.
- PostgreSQL and Redis expose their standard service ports in the Compose configuration; the API exposes port `3001`.
- pgAdmin is an optional tools-profile service and is not required for the core API/database/cache relationship.
- The Compose configuration includes environment-variable settings for database credentials, Redis authentication, JWT secrets, and an encryption key. Secret values should be supplied securely through the deployment environment and must not be committed as real production credentials.

## Meshery representation

The CareCompass infrastructure was imported into Meshery from a Docker Compose-based visualization file and represented as a design. The imported design is intended to communicate the relationships between the application's services and supporting infrastructure.

The Meshery representation includes Kubernetes-style resources such as Deployments, Services, persistent volume claims, and a NetworkPolicy corresponding to the service network. These are design-model resources representing the architecture; they should not be interpreted as evidence that the application has been deployed to a live Kubernetes cluster.

## Technologies and catalog keywords

Suggested technology terms for this initial catalog entry:

- Meshery
- Kubernetes
- Docker Compose
- PostgreSQL
- Redis
- Node.js
- TypeScript
- NestJS
- Prisma
- React Native
- Containerized application
- Persistent storage
- Application infrastructure

## Intended use

This design can serve as an architectural reference for:

- Understanding the main CareCompass backend services and their dependencies.
- Discussing how the API, database, cache, persistent storage, and optional administration tool fit together.
- Exploring a possible Kubernetes-oriented representation of a Compose-based development architecture.
- Learning and demonstrating infrastructure modeling with Meshery.

## Caveats and considerations

1. **Design, not deployment:** The Meshery design is an infrastructure visualization/model. A successful live Kubernetes deployment has not been verified as part of this submission.
2. **Development configuration:** The repository's Docker Compose configuration is a development-oriented setup. Review and harden configuration before any production use.
3. **Secrets:** Provide database passwords, Redis credentials, JWT secrets, encryption keys, and administration credentials through a secure secret-management mechanism. Do not reuse development defaults in production.
4. **Data protection:** Because CareCompass is a healthcare-oriented application concept, any real deployment handling personal or health information requires an appropriate privacy, security, access-control, backup, retention, and compliance review.
5. **Health and clinical use:** The project description is not a claim of clinical validation, medical-device approval, or replacement for professional medical advice.
6. **Optional pgAdmin:** pgAdmin is an operational convenience for development and administration, not a required public-facing application component.

## Current submission status

The Meshery Playground displayed a notification confirming that a request to publish the **Care Compass Infrastructure** design had been submitted for review. This document provides supporting project and architecture context for that initial submission. Catalog publication remains subject to the Meshery review process.

---

*Prepared as an initial, review-ready project and architecture summary. Keywords and metadata can be refined in a later revision.*
