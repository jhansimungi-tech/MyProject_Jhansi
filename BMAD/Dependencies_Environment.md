# Dependencies & Environment Requirements

## Runtime
- **Ruby 3.4+**: The language for the backend.
- **PostgreSQL 12+**: Primary data store. Requires `pgvector` for AI features.
- **Redis 7+**: Critical for background jobs and websocket pub/sub.

## Key Libraries (Gems/Packages)
- **Rails (7.1):** Web framework.
- **Vue (3.x):** Frontend framework.
- **Sidekiq / Sidekiq-Cron:** Job processing.
- **Devise / Devise_Token_Auth:** Authentication.
- **Pundit:** Authorization policies.
- **ActAsTaggableOn:** Tagging support.
- **Wisper:** Pub/Sub for decoupling business logic.

## External Services
- **Email:** SES, Sendgrid, or SMTP.
- **Storage:** AWS S3, Azure Blob, or GCS (for attachments).
- **Push Notifications:** FCM (Firebase).
