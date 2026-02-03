# Known Issues & Technical Debt

## Analysis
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

## Suggested Improvements (Refactoring)
- **Address TODOs:** Systematically review and resolve `TODO` comments, starting with core services (`send_on_facebook_service.rb`).
- **Extract Microservices:** For heavy lifting tasks like AI processing or email parsing.
- **Enhance Type Safety:** Adopt TypeScript more rigorously in the frontend (already in progress with `ts` config files).
- **Test Coverage:** Increase RSpec coverage for `services` and `listeners`.
