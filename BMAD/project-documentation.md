# Chatwoot Project Documentation

## 1. System Overview

**What does the project do?**
Chatwoot is an open-source, self-hosted customer engagement suite. It allows businesses to manage conversations with their customers across multiple channels (Website, Facebook, Twitter, WhatsApp, Email, etc.) from a single dashboard. It serves as an alternative to proprietary platforms like Intercom, Zendesk, and Salesforce Service Cloud.

**Who would use it and why?**
- **Customer Support Teams:** To handle inquiries efficiently from one place.
- **Businesses:** To own their customer data (privacy compliance) and customize their support workflows.
- **Developers:** To build custom support solutions or integrate chat features into their apps.

**Key Features:**
- **Omnichannel Support:** Unified inbox for various communication channels.
- **Live Chat Widget:** Customizable widget for websites.
- **Chatbots & Automation:** "Captain" AI agent, Dialogflow integration, and automation rules.
- **Collaboration:** Private notes, mentions, and team assignment.
- **Mobile Apps:** Support for iOS and Android (via React Native, though this repo focuses on the web/api core).

**Core Workflows:**
- **Customer:** Initiates chat via widget or messaging platform -> **System:** Routes to inbox -> **Agent:** Receives notification and replies -> **Customer:** Receives reply.
- **Campaigns:** Businesses send proactive messages to customer segments.

## 2. Setup & Installation Guide

### Prerequisites
- **Ruby:** 3.4.4
- **Node.js:** 24.x
- **Database:** PostgreSQL (with `pgvector` extension for AI features)
- **Redis:** For caching and background job queues.
- **Services:** Sidekiq (background jobs), Mailhog (development email capture).

### Environment Variables
Copy the example environment file to start:
```bash
cp .env.example .env
```
Key variables include:
- `IS_ENTERPRISE`: boolean (default false for FOSS)
- `postgres_plaftorm` / `redis_url`: DB connection strings.
- `FRONTEND_URL`: URL where the app is hosted.
- `SECRET_KEY_BASE`: Rails secret.

### Dependency Installation
**Backend:**
```bash
bundle install
```

**Frontend:**
```bash
# Using pnpm (version 10.x recommended)
pnpm install
```

### Local Development Steps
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

### Running Tests
**Backend (RSpec):**
```bash
bundle exec rspec
```

**Frontend (Vitest):**
```bash
pnpm run test
```

## 3. Architecture Documentation

**High-Level Architecture:**
Chatwoot follows a standard monolithic Rails architecture with a modern Vue.js frontend (SPA).

**Major Components:**
- **Frontend:** Vue.js 3 + Vite + TailwindCSS. The dashboard is a Single Page Application (SPA) consuming Rails APIs.
- **Backend:** Ruby on Rails 7.1. Handles business logic, API endpoints, authentication, and websocket connections (ActionCable).
- **Database:** PostgreSQL. Stores user data, conversations, messages, and vector embeddings (for AI).
- **Background Worker:** Sidekiq (Redis-backed). Handles email sending, webhooks, event processing, and AI tasks.
- **Cache/PubSub:** Redis. Used for caching, Sidekiq queues, and ActionCable pub/sub.

**Architecture Diagram (Mermaid):**
```mermaid
graph TD
    User[User / Agent] -->|HTTP/WebSocket| Nginx[Load Balancer / Nginx]
    Nginx -->|Traffic| Rails[Rails App (API + Web)]
    Nginx -->|Assets| Vite[Vite Dev Server / CDN]
    
    Rails -->|Reads/Writes| DB[(PostgreSQL)]
    Rails -->|Jobs| Redis[(Redis)]
    
    Redis -->|Process Jobs| Sidekiq[Sidekiq Worker]
    Sidekiq -->|Updates| DB
    Sidekiq -->|Emails| SMTP[SMTP Server]
    Sidekiq -->|Webhooks| ExtServices[External Services (Slack, Webhooks)]
    
    Rails -->|Real-time Events| ActionCable[ActionCable WebSocket]
    ActionCable -.->|Subscribes| Redis
```

## 4. Code Structure / Module Breakdown

**Folder Structure:**
- **`app/`**: Core application code.
    - **`controllers/`**: API and View controllers. Key namespace: `api/v1/` for the main dashboard API.
    - **`models/`**: ActiveRecord models (`Account`, `Inbox`, `Conversation`, `Message`).
    - **`services/`**: Business logic isolated from controllers (e.g., `MessageBuilder`, `Notification::PushNotificationService`).
    - **`listeners/`**: Event listeners for the Pub/Sub system (Wisper).
    - **`javascript/`**: Frontend source code.
        - **`dashboard/`**: The main agent dashboard Vue app.
        - **`widget/`**: The chat widget embedded on customer sites.
        - **`sdk/`**: Client-side SDK.
- **`config/`**: Configuration files (routes, database, initializers).
- **`db/`**: Database migrations and seeds.
- **`lib/`**: Custom libraries and modules (`ChatwootApp`, `ChatwootHub`).
- **`spec/`**: RSpec tests.

**Data Flow:**
1.  **Request:** Comes into `config/routes.rb` -> Dispatched to `Api::V1::...Controller`.
2.  **Logic:** Controller calls a `Service` (e.g., `Conversations::CreateService`).
3.  **Persistence:** Service interacts with `Model` (e.g., `Conversation`) to save to `PostgreSQL`.
4.  **Events:** Model/Service broadcasts events (via Wisper) -> `Listeners` react (e.g. `NotificationListener`).
5.  **Background:** Listeners enqueue `Sidekiq` jobs for async tasks (emails, webhooks).
6.  **Real-time:** `ActionCable` broadcasts updates to online agents via Websockets.

## 5. API Documentation

Chatwoot provides a comprehensive REST API.

**Key Endpoints:**

| Method | Route | Description |
| :--- | :--- | :--- |
| **POST** | `/api/v1/accounts` | Create a new account |
| **GET** | `/api/v1/accounts/{id}/conversations` | List conversations for an account |
| **POST** | `/api/v1/accounts/{id}/conversations` | Create a new conversation |
| **POST** | `/api/v1/accounts/{id}/conversations/{id}/messages` | Send a message (reply) |
| **GET** | `/api/v1/accounts/{id}/inboxes` | List inboxes |
| **POST** | `/public/api/v1/inboxes/{id}/contacts` | Create a contact (Public API) |

**Authentication:**
- **Agent/Admin API:** Requires `api_access_token` header (Token-based).
- **Client/Public API:** Uses Inbox identifier or Source ID.

**Common Errors:**
- `401 Unauthorized`: Invalid or missing token.
- `404 Not Found`: Resource does not exist or user lacks permission (scoped by Account).
- `422 Unprocessable Entity`: Validation errors (missing fields).

## 6. Usage Examples / Workflows

### Workflow 1: Customer Starts a Conversation (via API)
*Scenario: A custom mobile app wants to start a chat.*

1.  **Create Contact:**
    ```bash
    POST /public/api/v1/inboxes/{inbox_identifier}/contacts
    {
      "name": "John Doe",
      "email": "john@example.com"
    }
    ```
2.  **Start Conversation:**
    ```bash
    POST /public/api/v1/inboxes/{inbox_identifier}/contacts/{source_id}/conversations
    {
      "content": "Hello, I need help!"
    }
    ```

### Workflow 2: Agent Replies to a Message
*Scenario: An agent replies from the dashboard.*

1.  **Get Conversation Details:**
    ```bash
    GET /api/v1/accounts/1/conversations/5
    H: api_access_token: <agent_token>
    ```
2.  **Send Reply:**
    ```bash
    POST /api/v1/accounts/1/conversations/5/messages
    H: api_access_token: <agent_token>
    {
      "content": "Hi John, sure via can help!",
      "message_type": "outgoing"
    }
    ```

## 7. Dependencies & Environment Requirements

**Runtime:**
- **Ruby 3.4+**: The language for the backend.
- **PostgreSQL 12+**: Primary data store. Requires `pgvector` for AI features.
- **Redis 7+**: Critical for background jobs and websocket pub/sub.

**Key Libraries (Gems/Packages):**
- **Rails (7.1):** Web framework.
- **Vue (3.x):** Frontend framework.
- **Sidekiq / Sidekiq-Cron:** Job processing.
- **Devise / Devise_Token_Auth:** Authentication.
- **Pundit:** Authorization policies.
- **ActAsTaggableOn:** Tagging support.
- **Wisper:** Pub/Sub for decoupling business logic.

**External Services:**
- **Email:** SES, Sendgrid, or SMTP.
- **Storage:** AWS S3, Azure Blob, or GCS (for attachments).
- **Push Notifications:** FCM (Firebase).

## 8. Known Issues & Technical Debt

**Analysis:**
- **Codebase TODOs:** A search revealed numerous `TODO` and `FIXME` comments scattered across the codebase, particularly in:
    - **Services:** `Facebook::SendOnFacebookService`, `Notification::EmailNotificationService`.
    - **Models:** `Article`, `Campaign`, `Message`.
    - **Frontend:** `login/Index.vue`.
    - **Configuration:** `features.yml`.
    These often indicate incomplete features, pending refactors, or temporary workarounds.
- **Monolithic Controllers:** Some controllers in `Api::V1` can be large and handle too much logic, though the `service` pattern is used to mitigate this.
- **Frontend/Backend Coupling:** While separated in folders, the deployment is often coupled (Rails serving the SPA or hosting it alongside).
- **Testing Gaps:** Startups often prioritize features over test coverage. While `spec` exists, coverage on edge cases or complex integrations (like specific webhook failures) might be thin.
- **Performance:** Polling or heavy queries in `ConversationsController` can benefit from optimization as data grows. `pgvector` adds load to Postgres.
- **Legacy Code:** Presence of `devise_overrides` suggests customization of auth that might be brittle during upgrades.
- **Documentation:** The sheer volume of features (Captain, Campaigns, Integrations) means keeping documentation in sync with code is a constant challenge.

**Suggested Improvements (Refactoring):**
- **Address TODOs:** Systematically review and resolve `TODO` comments, starting with core services (`send_on_facebook_service.rb`).
- **Extract Microservices:** For heavy lifting tasks like AI processing or email parsing.
- **Enhance Type Safety:** Adopt TypeScript more rigorously in the frontend (already in progress with `ts` config files).
- **Test Coverage:** Increase RSpec coverage for `services` and `listeners`.
