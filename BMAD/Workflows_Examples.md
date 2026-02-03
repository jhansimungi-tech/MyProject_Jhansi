# Usage Examples / Workflows

## Workflow 1: Customer Starts a Conversation (via API)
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

## Workflow 2: Agent Replies to a Message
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
