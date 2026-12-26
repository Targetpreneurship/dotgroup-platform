# Platform and Service Integration Architecture

**Status:** Design only. No services, APIs, events or deployments have been built.

**Purpose:** Define how DOTGROUP services connect to one central platform while preserving service ownership, security and a clear path for DoBot.

**Guiding rule:** One platform, many services. Shared capabilities are built once; each service owns its user journey, business rules and data.

---

## 1. Platform layers

### 1.1 Experience layer

- Official homepage at `dotgroup.top`.
- Member-facing services at their planned subdomains.
- Administrative console at the proposed `platform.dotgroup.top`.
- Future DoBot surfaces, including `dobot.dotgroup.top`, when Stage 6 begins.
- Possible in-service assistant entry points later, subject to product and security approval.

The experience layer should use a shared design system, accessibility standards, responsive behavior and consistent brand rules. Service-specific experiences can differ in detail, but core patterns for authentication, navigation, notifications, consent and error states should be consistent.

### 1.2 Integration layer

The integration layer sits between experiences and services/platform services. It may include:

- API gateway or aggregation layer for external/client access.
- Backend-for-frontend (BFF) or service-specific APIs for browser/mobile experiences.
- Authentication delegation and token/session handling.
- Request validation, rate limiting and abuse protection.
- Service discovery or routing.
- Contract validation and versioning.
- Caching where appropriate and safe.

The exact split between gateway, BFF and direct service calls is an implementation decision. The important principle is that client requests are authenticated, authorised, validated and routed through controlled interfaces. There is no direct database access from browsers.

### 1.3 Platform services

Shared platform capabilities include:

- Central identity, authentication, sessions and MFA.
- Roles, permissions, scopes and service entitlements.
- Notifications and notification preferences.
- Organisational knowledge and content publication.
- Audit events and security monitoring hooks.
- Integration events/outbox.
- Feature flags and configuration.
- Shared design/component libraries where appropriate.
- Operational health, observability and deployment controls.

Platform services should have clear owners and service-level objectives. They should not become a hidden bottleneck for every small service operation; services can own domain-specific processing while using shared platform capabilities.

### 1.4 Service layer

Each service owns:

- Its user journey and product rules.
- Its database schema and domain data.
- Its application logic and APIs.
- Its content and moderation where applicable.
- Its tests, deployment and operational ownership within the agreed platform.

Services must not duplicate central identity/credential data or write directly into another service’s private schema. They use the platform for shared concerns and approved interfaces for cross-service data.

### 1.5 Data foundation

The central database foundation is described in `docs/CENTRAL-DATABASE-DESIGN.md`. Schemas separate identity, platform, knowledge and service data. Access is controlled by database roles, application authorization and, where applicable, Row Level Security.

### 1.6 Future DoBot layer

DoBot is a future consumer/orchestrator of the platform, not a parallel platform. It will use authorised tools/APIs, approved knowledge retrieval and member-scoped memory. Its operational data is planned for an isolated future schema. DoBot must not bypass service permissions or own the central identity.

---

## 2. Integration patterns

### 2.1 Synchronised APIs

Use synchronous request/response when the user needs an immediate result:

- Authentication/session checks.
- Reading member-visible data.
- Creating/updating a resource where the user expects immediate confirmation.
- Authorization/entitlement checks.

Guidelines:

- Contract-first interface definitions where practical.
- Clear error model and status semantics.
- Request validation and size limits.
- Pagination for lists.
- Idempotency for retryable mutating requests.
- Versioning strategy that avoids breaking clients silently.
- Observability for latency, errors and saturation.

HTTP/JSON is a reasonable reference style, but the final protocol is an implementation choice. GraphQL, gRPC or other styles may be appropriate for specific internal clients; the important requirements are explicit contracts, authorization, observability and versioning.

### 2.2 Asynchronous events

Use events for state changes and downstream updates where immediate response is not required:

- Registration/verification completed.
- Entitlement granted/revoked.
- Notification requested.
- Content published/changed.
- Moderation/action taken.
- DoBot-related operational events later (after approval).

Guidelines:

- Transactional outbox for reliable publication from database changes.
- At-least-once delivery is common; consumers must be idempotent.
- Define event schemas, versioning and compatibility.
- Use ordering keys where ordering matters; do not assume global ordering.
- Retry with backoff; dead-letter/replay for failures.
- Keep event payloads free of secrets and unnecessary personal data.
- Document the producer/consumer owner and expected behavior.

Example flow: a member registers → identity service commits the member and an outbox event → platform/notification service consumes it → a verification/notification is sent according to policy → the member can access authorized services only after the required state is met.

### 2.3 Shared authentication and authorization

- One central identity/authentication path.
- Standard protocol approaches such as OIDC/OAuth 2.0 may be used where appropriate; the final design is to be confirmed.
- Members authenticate once and access authorized services through scoped sessions/tokens.
- Service-to-service calls use machine identities with narrow scopes, not member passwords.
- Access decisions combine authentication, role/permission, service entitlement and resource ownership.
- Tokens/credentials are kept out of logs, URLs and client storage where inappropriate.
- Administrative access requires stronger controls and audit.
- DoBot tools receive the minimum scope needed for a specific action.

### 2.4 Data and file integration

- Databases are for structured data and metadata, not large binary blobs where object storage is more appropriate.
- Media/uploads need validation, virus/abuse considerations where relevant, safe URLs/references and lifecycle rules.
- Cross-service file sharing must define ownership, access and deletion.
- Search, if used, must respect the same access controls as the underlying data.
- Caching must not leak private data across users or sessions.

### 2.5 Notifications and communication

- Notifications are requested through the platform, with member preferences and channel rules.
- Transactional/security messages may have mandatory channels subject to policy.
- Marketing/optional communications require appropriate consent.
- Notification payloads should be minimal and safe to display.
- Delivery failures are visible to the owning system and monitored.

---

## 3. Service boundaries and data ownership

| Concern | Rule |
|---|---|
| Member identity | Central identity owns the member record and credentials. Services reference the member; they do not duplicate credentials. |
| Profile | Shared profile basics are centrally managed; service-specific details belong to the service. |
| Authorization | Platform/identity provides roles, permissions and entitlements; services enforce resource-level rules. |
| Domain data | The owning service owns and writes its schema. Other services use approved APIs/events/views. |
| Notifications | Platform stores/delivers shared notifications; services request them through approved interfaces. |
| Audit | Platform/security owns audit records; systems write authorized events through controlled paths. |
| Knowledge | Knowledge owner/publisher controls content; consumers retrieve through approved interfaces. |
| Media | Storage owner handles files; services store metadata/references and define access. |
| Payments/financial data | Out of scope until explicitly designed and approved; never place card data in DoBot or general service logs. |

Cross-service access should be justified by a user journey or operational need. “Because it is convenient” is not sufficient for private member data.

---

## 4. Example integration flows

### 4.1 First member experience

1. Member uses the homepage login/registration entry point.
2. Central identity authenticates/register the member, with verification/consent as designed.
3. Identity creates/updates the central member record and relevant audit events.
4. The platform determines applicable entitlements/default service access.
5. The member is directed to an authorized service, such as DoSpace, only after the required conditions are met.
6. DoSpace reads the member context through approved interfaces and writes its own domain data.

No service should create a second password or registration record.

### 4.2 Service action with cross-service data

1. A member performs an action in a service.
2. The service authenticates/authorizes the member and checks the relevant entitlement/ownership.
3. The service writes its own data and an outbox event in one transaction where appropriate.
4. Downstream services/platform consumers react asynchronously if needed.
5. The user receives a response based on the service’s contract; eventual consistency is handled in the UI where relevant.
6. Sensitive actions are audited.

### 4.3 Future DoBot tool action

1. The member asks DoBot to perform a scoped action.
2. DoBot orchestrates, checks policy/entitlements and identifies the required tool.
3. DoBot requests the action through an authorised interface, possibly with confirmation/step-up.
4. The tool/service performs the action and returns a result.
5. DoBot explains the result and records an audit/tool event without secrets.
6. High-risk actions require explicit approval and may escalate to a human.

DoBot must not read or write service data through a privileged path that ordinary service users cannot access.

---

## 5. API and event contract principles

- One owner per interface/domain.
- Clear versioning and deprecation policy.
- Backward-compatible changes by default; breaking changes require planning and communication.
- Validate inputs and reject unknown/unsafe values appropriately.
- Use consistent error codes and human-safe messages; do not leak internals.
- Rate limit and abuse-protect public/expanded endpoints.
- Authenticate and authorize every request, including service-to-service calls.
- Include correlation/request IDs for tracing.
- Log safely: no secrets, tokens, full card data or unnecessary personal data.
- Test contracts, failure paths, retries, permissions and pagination.
- Document data retention and deletion for event/message payloads where needed.

---

## 6. Deployment, operations and observability

Planned operating model:

- Separate development, staging and production environments.
- Automated build/test/deployment pipeline with security checks.
- Infrastructure configuration under version control or a controlled platform, with secrets in a secret manager.
- Health checks, logging, metrics and tracing.
- Alerting for availability, errors, latency, queue/event backlog and security anomalies.
- Feature flags and safe rollout/rollback for platform and service changes.
- Backups and restore tests for the data foundation.
- On-call/ownership and incident processes.
- Dependency patching and vulnerability management.
- Performance/load testing before significant scaling.

Service owners are responsible for their service’s operational behavior within platform standards. Platform owners are responsible for shared platform reliability and security.

---

## 7. DoBot integration points (future)

DoBot will integrate through the same platform boundaries, with additional safety controls:

- Identity/entitlement context for the acting member or staff member.
- Approved knowledge retrieval with access filtering.
- Service APIs for read/actions, scoped and audited.
- Notification platform for approved messages.
- Support/handoff tooling.
- Future wallet/payment gateway only through an approved integration, with no card/secret handling in DoBot.
- Observability and audit for assistant/tool actions.
- A future isolated DoBot data schema for conversations, memory, evaluations and operational records.

Integration preparation includes contracts, permissions, retention, evaluation and failure handling. No DoBot tool should be able to escalate its own permissions or access another member’s data.

---

## 8. Service onboarding checklist

Before a new service goes live or connects to the platform:

1. Confirm product scope, user journey and service owner.
2. Define data classification, privacy/retention and member relationships.
3. Define schema, migrations, roles and RLS/access tests.
4. Define API/event contracts and authorization rules.
5. Integrate central identity/entitlements and session handling.
6. Add audit/events for sensitive or consequential actions.
7. Add observability, rate limits, error handling and recovery.
8. Test accessibility, responsive behavior, security and cross-service boundaries.
9. Confirm deployment/rollback and operational ownership.
10. Obtain the required approvals before DNS, production data, payments or launch.

---

## 9. Non-goals and open decisions

**Non-goals for Stage 1:**

- No integration code, API gateway, event bus, service or deployment is built.
- No choice of commercial vendor/provider is committed.
- DoBot is not built.
- Live DNS, production database changes, payments and destructive operations are not authorized.

**Open decisions:**

- Final API/gateway/BFF topology and protocol standards.
- Event broker/messaging approach and operational requirements.
- Token/session architecture and client storage rules.
- Which services read which shared profile/knowledge fields.
- Observability stack and service-level objectives.
- DoBot tool/action contract details and approval thresholds.
