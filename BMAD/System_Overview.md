# System Overview

## What does the project do?
Chatwoot is an open-source, self-hosted customer engagement suite. It allows businesses to manage conversations with their customers across multiple channels (Website, Facebook, Twitter, WhatsApp, Email, etc.) from a single dashboard. It serves as an alternative to proprietary platforms like Intercom, Zendesk, and Salesforce Service Cloud.

## Who would use it and why?
- **Customer Support Teams:** To handle inquiries efficiently from one place.
- **Businesses:** To own their customer data (privacy compliance) and customize their support workflows.
- **Developers:** To build custom support solutions or integrate chat features into their apps.

## Key Features
- **Omnichannel Support:** Unified inbox for various communication channels.
- **Live Chat Widget:** Customizable widget for websites.
- **Chatbots & Automation:** "Captain" AI agent, Dialogflow integration, and automation rules.
- **Collaboration:** Private notes, mentions, and team assignment.
- **Mobile Apps:** Support for iOS and Android (via React Native, though this repo focuses on the web/api core).

## Core Workflows
- **Customer:** Initiates chat via widget or messaging platform -> **System:** Routes to inbox -> **Agent:** Receives notification and replies -> **Customer:** Receives reply.
- **Campaigns:** Businesses send proactive messages to customer segments.
