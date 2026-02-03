# Setup & Installation Guide

## Prerequisites
- **Ruby:** 3.4.4
- **Node.js:** 24.x
- **Database:** PostgreSQL (with `pgvector` extension for AI features)
- **Redis:** For caching and background job queues.
- **Services:** Sidekiq (background jobs), Mailhog (development email capture).

## Environment Variables
Copy the example environment file to start:
```bash
cp .env.example .env
```
Key variables include:
- `IS_ENTERPRISE`: boolean (default false for FOSS)
- `postgres_plaftorm` / `redis_url`: DB connection strings.
- `FRONTEND_URL`: URL where the app is hosted.
- `SECRET_KEY_BASE`: Rails secret.

## Dependency Installation
**Backend:**
```bash
bundle install
```

**Frontend:**
```bash
# Using pnpm (version 10.x recommended)
pnpm install
```

## Local Development Steps
1.  **Database Setup:**
    ```bash
    # Prepare database (create, migrate, seed)
    rake db:chatwoot_prepare
    ```
2.  **Start Servers:**
    You can run frontend and backend separately or together.
    
    **Together (Recommended):**
    ```bash
    # Uses foreman/overmind to run Procfile.dev
    bin/dev
    # OR
    foreman start -f Procfile.dev
    ```
    
    **Separately:**
    - Rails Server: `bundle exec rails s`
    - Sidekiq (Worker): `bundle exec sidekiq -C config/sidekiq.yml`
    - Frontend Dev Server: `pnpm run dev` (runs Vite)

## Running Tests
**Backend (RSpec):**
```bash
bundle exec rspec
```

**Frontend (Vitest):**
```bash
pnpm run test
```
