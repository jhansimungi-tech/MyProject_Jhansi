# Code Structure / Module Breakdown

## Folder Structure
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

## Data Flow
1.  **Request:** Comes into `config/routes.rb` -> Dispatched to `Api::V1::...Controller`.
2.  **Logic:** Controller calls a `Service` (e.g., `Conversations::CreateService`).
3.  **Persistence:** Service interacts with `Model` (e.g., `Conversation`) to save to `PostgreSQL`.
4.  **Events:** Model/Service broadcasts events (via Wisper) -> `Listeners` react (e.g. `NotificationListener`).
5.  **Background:** Listeners enqueue `Sidekiq` jobs for async tasks (emails, webhooks).
6.  **Real-time:** `ActionCable` broadcasts updates to online agents via Websockets.
