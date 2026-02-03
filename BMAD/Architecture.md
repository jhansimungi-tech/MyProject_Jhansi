# Architecture Documentation

## High-Level Architecture
Chatwoot follows a standard monolithic Rails architecture with a modern Vue.js frontend (SPA).

## Major Components
- **Frontend:** Vue.js 3 + Vite + TailwindCSS. The dashboard is a Single Page Application (SPA) consuming Rails APIs.
- **Backend:** Ruby on Rails 7.1. Handles business logic, API endpoints, authentication, and websocket connections (ActionCable).
- **Database:** PostgreSQL. Stores user data, conversations, messages, and vector embeddings (for AI).
- **Background Worker:** Sidekiq (Redis-backed). Handles email sending, webhooks, event processing, and AI tasks.
- **Cache/PubSub:** Redis. Used for caching, Sidekiq queues, and ActionCable pub/sub.

## Architecture Diagram

![System Architecture](diagrams/architecture.png)

*(Note: The diagram source code is available in `diagrams/architecture.mmd`)*
