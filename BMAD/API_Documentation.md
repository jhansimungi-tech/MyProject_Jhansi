# API Documentation

Chatwoot provides a comprehensive REST API.

## Key Endpoints

| Method | Route | Description |
| :--- | :--- | :--- |
| **POST** | `/api/v1/accounts` | Create a new account |
| **GET** | `/api/v1/accounts/{id}/conversations` | List conversations for an account |
| **POST** | `/api/v1/accounts/{id}/conversations` | Create a new conversation |
| **POST** | `/api/v1/accounts/{id}/conversations/{id}/messages` | Send a message (reply) |
| **GET** | `/api/v1/accounts/{id}/inboxes` | List inboxes |
| **POST** | `/public/api/v1/inboxes/{id}/contacts` | Create a contact (Public API) |

## Authentication
- **Agent/Admin API:** Requires `api_access_token` header (Token-based).
- **Client/Public API:** Uses Inbox identifier or Source ID.

## Common Errors
- `401 Unauthorized`: Invalid or missing token.
- `404 Not Found`: Resource does not exist or user lacks permission (scoped by Account).
- `422 Unprocessable Entity`: Validation errors (missing fields).
