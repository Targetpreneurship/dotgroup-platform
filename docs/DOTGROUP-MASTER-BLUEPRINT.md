# DOTGROUP Master Development Blueprint — Stage 1

**Status:** Draft for review.  
**Scope:** Architecture, technical documentation and development roadmap only.  
**Important:** This is a design document. No application code, database migration, DNS record, deployment, payment or production change has been made.

**Repository:** `dotgroup-platform`  
**Official main domain:** `dotgroup.top`  
**Guiding principle:** ONE DOTGROUP. ONE CENTRAL PLATFORM. ONE SHARED DATABASE FOUNDATION. ONE UNIFIED DOBOT. MANY CONNECTED SERVICES.

---

## 0. Purpose, principles and scope

DOTGROUP is planned as one connected digital ecosystem rather than a collection of unrelated websites. Every service will share a central platform foundation, a common member identity and a central database architecture. DoBot will be one unified AI system with specialised assistants, not a set of independent bots.

This Stage 1 document set defines the intended direction so that later work can be built consistently. It does not authorise live deployment, DNS changes, production database changes, live payments or destructive operations.

### Guiding principles

1. **One DOTGROUP.** One brand, one domain strategy, one user experience and one governance model.
2. **One central platform.** Shared identity, access, integration, notification, knowledge and audit capabilities are built once and reused.
3. **One shared database foundation.** A single logical database foundation with clear schema and data-ownership boundaries, not a separate database per service.
4. **One unified DoBot.** One AI control plane and memory/tooling model, with specialised assistants as personas or capabilities inside that system.
5. **Many connected services.** Each service can have its own data, user journey and engineering team, but all must connect through the shared foundation.
6. **Register once, access authorised services.** There is no separate registration system for each service.
7. **Security and privacy by design.** Protection is built into requirements, architecture and testing, not added at the end.
8. **Documented before built.** Stage 1 defines contracts and boundaries before implementation.
9. **Approved changes only.** DNS, live payments, production databases, destructive operations and deployments require explicit approval.
10. **No false assurance.** The system will never be described as completely hack-proof. Security is continuous and layered.

### Document set

| Document | Purpose |
|---|---|
| `docs/DOTGROUP-MASTER-BLUEPRINT.md` | This master blueprint: identity, domains, platform, database, authentication, administration, DoBot, integration, security and roadmap summary. |
| `docs/DOMAIN-AND-SERVICE-MAP.md` | Full planned hostname map, working service scopes, infrastructure hostnames and domain governance. |
| `docs/CENTRAL-DATABASE-DESIGN.md` | Central database architecture, schema plan, core tables, data boundaries, Row Level Security, events, backups and growth path. |
| `docs/DOBOT-FUTURE-ARCHITECTURE.md` | DoBot as one unified AI system, its eight specialised assistants, memory, knowledge, tools, guardrails, integration points and future requirements. |
| `docs/SECURITY-AND-DATA-PROTECTION.md` | Security and privacy controls, authentication, authorisation, administration, data protection, audit, testing and incident response. |
| `docs/DEVELOPMENT-ROADMAP.md` | Stages 1–6, deliverables, exit criteria, approval gates, testing approach, risks and current status. |
| `docs/PLATFORM-AND-SERVICE-INTEGRATION.md` | Platform layers, API and event integration patterns, service boundaries, deployment, observability and DoBot integration points. |

### Current status

Stage 1 is being prepared for review. The repository contains documentation only at this point. Stage 2, the official homepage, must not begin until this blueprint is reviewed and approved.

---

## 1. DOTGROUP identity and organisational structure

### 1.1 Brand identity

DOTGROUP is a unified digital ecosystem brand. Its public face is the domain `dotgroup.top`, with service names using the “Do” prefix where planned: DoBot, DoSpace, Do Web, DoChat, DoCommunity, DoLearn, DOTGROUP TV, DOCART and DoHost.

Planned brand elements:

- **Brand name:** DOTGROUP.
- **Main domain:** `dotgroup.top`.
- **Primary colours:** blue, white and red.
- **Logo:** a globe-and-arrow mark. The original supplied asset is not yet available. A placeholder location will be prepared, and the original logo must be supplied before final branding. The original must not be distorted, recoloured or approximated without approval.
- **Tone:** professional, credible, modern and human. The ecosystem should feel connected and dependable, not like a collection of startup experiments.

Proposed mission statement:

> DOTGROUP connects people and opportunities through a shared digital ecosystem of connected services, built on one trusted platform.

Proposed motto:

> **ONE DOTGROUP. ONE FUTURE.**

These are proposals for review. The final mission and motto should be confirmed before they are used in public homepage copy.

### 1.2 Organisational structure

The following structure is proposed for the new ecosystem. It is a governance and operating model, not a claim about existing staff.

| Function | Proposed accountability |
|---|---|
| DOTGROUP leadership | Vision, partnerships, funding/approval decisions, final ecosystem direction. |
| Platform core | Shared platform engineering, identity and access, integration, infrastructure and reusable platform services. |
| Product teams | One or more product teams per service or service group, covering product, design, engineering and quality. |
| DoBot / AI | AI architecture, model and provider strategy, assistant safety, evaluation, memory governance and integration. This team is future-facing and must not block Stage 2. |
| Security and trust | Security engineering, operations, monitoring, incident response, abuse/moderation coordination and secure delivery. |
| Data and privacy | Data governance, classification, retention, privacy requests, compliance coordination and analytics governance. |
| Legal and compliance | Contracts, terms, privacy, regulatory review, payments/financial review where applicable. |
| Customer support and community | Member support, communications, community management and feedback. |

Proposed governance bodies:

- **Architecture Review Board:** approves platform-level decisions, data boundaries, service integration patterns and DoBot architecture changes.
- **Product Council:** coordinates service priorities, user journeys and shared experience decisions.
- **Security and Trust Committee:** reviews risk, security requirements, incidents and privileged access.
- **Data Protection review:** reviews personal data processing, retention, consent and data-subject requests.

Decision rights should be explicit. Platform-level changes that affect identity, data ownership, security or shared contracts require architecture and security review. Service-level changes remain with the service product team within its agreed boundaries.

### 1.3 Shared brand and service language

- Use one DOTGROUP brand system across the homepage and services.
- Use consistent service naming and descriptive subtitles.
- The homepage should explain the ecosystem as a whole, not only one product.
- Login and registration should point to one central identity experience, not separate service-specific flows.
- Service-specific terminology should be defined during each service’s build stage and documented there.

---

## 2. Main domain and subdomain architecture

### 2.1 Domain strategy

The official main domain is `dotgroup.top`. Every DOTGROUP service must operate under this domain using its own subdomain. Unrelated root domains must not be used for DOTGROUP services.

Planned addresses:

| Service | Planned hostname |
|---|---|
| Main website | `dotgroup.top` |
| DoBot | `dobot.dotgroup.top` |
| DoSpace | `dospace.dotgroup.top` |
| Do Web | `doweb.dotgroup.top` |
| DoChat | `dochat.dotgroup.top` |
| DoCommunity | `docommunity.dotgroup.top` |
| DoLearn | `dolearn.dotgroup.top` |
| DOTGROUP TV | `tv.dotgroup.top` |
| DOCART | `docart.dotgroup.top` |
| DoHost | `dohost.dotgroup.top` |

Proposed infrastructure hostnames are documented separately in `docs/DOMAIN-AND-SERVICE-MAP.md`. They are not customer-facing services and should not be presented as additional public brands without approval.

**No live DNS, TLS, routing or deployment configuration has been made.** All hostnames are planned. DNS, certificates, redirects and deployment require explicit approval before they are configured.

### 2.2 Domain principles

- One apex domain for the official main website.
- One subdomain per planned customer-facing service.
- Infrastructure hostnames are separated from customer-facing service names.
- HTTPS is required for all planned public services.
- Redirects, if used, must be deliberate, documented and approved.
- Domain changes go through change control and are reviewed for brand, security and user-impact impact.
- The domain strategy must not create parallel registration or login systems on different roots.

---

## 3. Central database architecture

The ecosystem is designed around one central database foundation. The proposed reference implementation is a managed relational database, PostgreSQL, because it provides strong integrity, relational constraints, Row Level Security, JSON support for flexible metadata and a mature operational ecosystem. The specific hosting model and vendor are not decided in Stage 1.

The foundation will use schemas to separate responsibility:

- **Identity:** members, credentials, sessions, MFA and consent.
- **Platform:** roles, permissions, member roles, service entitlements, notifications, audit and integration events.
- **Knowledge:** organisational knowledge and content used by services and DoBot.
- **Service schemas:** one schema per service, such as `dospace`, `doweb`, `dochat`, `docommunity`, `dolearn`, `tv`, `docart` and `dohost`.
- **DoBot (future):** an isolated schema for assistant definitions, conversations, messages, memory and operational data. It must not be created or populated during Stage 1.

Core rules:

- One shared `member` identity is the reference for every service.
- Services must not duplicate credentials or create separate registration systems.
- Each service owns its schema and its data. Cross-schema access is controlled and deliberate.
- Central identity data is readable only through approved services and controlled interfaces.
- Audit records are append-only and describe who did what, when and on what target.
- Reliable events support service-to-service state changes without tight coupling.
- Row Level Security is used as defence in depth, not as a replacement for application-level authorisation.
- The design supports new services, new tables, partitioning, archival and read scaling without requiring a complete rebuild.

The central database also includes a reusable worldwide cascading geographical location system for registration and all services, documented in `docs/GEOGRAPHICAL-LOCATION-SYSTEM.md`. It supports country-specific administrative hierarchies, cascading searchable dropdowns, data sources, verification and import processes. No geographical dataset is imported in Stage 1; worldwide coverage is not claimed.

Full details, table inventory, access rules and growth path are in `docs/CENTRAL-DATABASE-DESIGN.md`.

---

## 4. Central member registration and authentication

Members register once through the central identity experience. The registration entry point is not duplicated per service.

Planned registration and authentication capabilities:

- One registration flow with clear consent and data-use explanations.
- Email and/or phone verification, subject to the final product decision.
- Strong password storage using a current adaptive hashing algorithm; never plaintext or reversible passwords.
- Multi-factor authentication, with support for authenticator apps and passkeys where feasible.
- Secure session handling with short-lived access where appropriate, rotating refresh tokens, device/session visibility and revocation.
- Account recovery that is resilient to social engineering and does not expose sensitive information.
- Central profile management, preferences and consent records.
- Service entitlements that determine which authorised services a member may access.
- Separate, equally protected authentication for administrators and staff.
- Account linking and merge rules for legitimate identity cases, with audit and human review where needed.
- Deletion and erasure processes that respect legal retention obligations.

The central identity service will be built as part of the platform foundation before or with the first consumer service. In Stage 2, homepage login and registration entry points must not become a separate registration system. If the central identity service is not yet available, the homepage should present the entry points as planned or clearly state that the central sign-in is coming, rather than creating a local account form.

---

## 5. Shared member identity across all services

The shared identity is based on a stable internal member identifier, separate from display names, handles and mutable profile data.

Planned identity principles:

- One member record per person per account, with a stable identifier used by every service.
- One central profile for shared basics, with service-specific data owned by the relevant service.
- Centralised roles, permissions and entitlements so access is consistent and auditable.
- Shared notifications and preferences where the member chooses them.
- Service data references the central member identifier rather than storing a parallel identity.
- No service may create its own credential store for members.
- Cross-service access uses scoped tokens, sessions or service-to-service credentials, never shared passwords.
- Identity changes, entitlement changes and profile changes are audited.
- Migration and merge behaviour for legacy or duplicated accounts must be explicit, tested and reversible where possible.

The central database design and security details are covered in the database and security documents.

---

## 6. Administrative architecture

Administration is treated as a protected application surface, not as a set of open back-office pages.

Planned administrative model:

- A dedicated administrative console, proposed at `platform.dotgroup.top`, with clear separation from the public homepage.
- Role-based and scope-based access: global administrators, service administrators, moderators, support staff and analysts receive only the access needed for their work.
- Multi-factor authentication and strong session controls for all administrative access.
- Least privilege, separation of duties and just-in-time elevation for sensitive actions.
- Explicit approval workflows for high-impact changes such as account suspension, entitlement changes, data exports or privileged access.
- Immutable audit records for administrative actions, including actor, time, target, action, outcome and context.
- No silent impersonation. Any support impersonation must be logged, time-bound and approved under policy.
- Data minimisation: administrators see only the fields needed for their task; sensitive data is masked or restricted.
- Content moderation, user management, entitlement management, configuration and reporting responsibilities are defined per service.
- Break-glass access is exceptional, monitored and reviewed after use.
- Administrative interfaces receive the same security testing and dependency controls as public services.

The administrative architecture is summarised here and expanded in the security and database documents.

---

## 7. Future DoBot architecture

DoBot is planned as **one unified internal DOTGROUP AI system**, not eight independent bots. Its specialised assistants are capabilities or personas inside one system, sharing orchestration, memory, knowledge, tools, governance and observability.

The eight planned specialised assistants are:

- DoBot Guide
- DoBot Earn
- DoBot Business
- DoBot Creator
- DoBot Learn
- DoBot Support
- DoBot Wallet
- DoBot Developer

The intended architecture includes a central orchestrator, an assistant registry, member context and entitlements, memory, retrieval over organisational knowledge, tool/action access to service APIs, guardrails, human escalation, audit and evaluation. DoBot must respect member permissions and service boundaries. Consequential actions, especially financial or wallet actions, require approved flows and explicit authorisation.

DoBot is documented in detail in `docs/DOBOT-FUTURE-ARCHITECTURE.md`. Stage 1 prepares the architecture and integration points only. No DoBot model work, assistant build or autonomous action system is in scope now.

---

## 8. Service integration architecture

All services connect through one platform integration model rather than bespoke point-to-point integrations.

The proposed architecture has these layers:

1. **Experience layer:** public homepage, member-facing services and administrative console.
2. **Integration layer:** API gateway or backend-for-frontend contracts, authentication delegation, rate limiting, request validation and service discovery.
3. **Platform services:** identity, roles and entitlements, notifications, knowledge, audit, events and shared design components.
4. **Service layer:** each service owns its user journey, business rules and schema.
5. **Data foundation:** the central database and controlled cross-service access.
6. **Future DoBot layer:** orchestration, assistants, memory, knowledge retrieval, tools and guardrails.
7. **Cross-cutting layer:** observability, security, auditing, feature flags, deployment and incident management.

Integration patterns:

- Synchronised APIs for queries and immediate user-facing actions.
- Asynchronous events for state changes that do not need to block the user.
- Transactional outbox patterns to avoid lost events.
- Idempotent consumers and event versioning.
- Contract-first interfaces with clear ownership and versioning.
- Central authentication with scoped authorisation for service calls.
- Data ownership rules: one writer per fact; other services read through approved APIs, views or events.
- Shared design system and accessibility standards where the experience is connected.
- Feature flags and safe rollout for platform-wide changes.

A proposed layered view:

```text
┌──────────────────────────────────────────────────────────────┐
│                     DOTGROUP ECOSYSTEM                       │
│  Main site   DoBot   DoSpace   Do Web   DoChat   DoCommunity │
│  DoLearn     DOTGROUP TV   DOCART   DoHost                     │
└───────────────────────────┬──────────────────────────────────┘
                            │ HTTPS, scoped identity, APIs/events
┌───────────────────────────▼──────────────────────────────────┐
│                     PLATFORM FOUNDATION                      │
│  Identity & access  |  API/integration  |  Notifications     │
│  Knowledge          |  Admin & audit  |  Feature flags        │
└───────────────────────────┬──────────────────────────────────┘
                            │ schemas, controlled access, events
┌───────────────────────────▼──────────────────────────────────┐
│                CENTRAL DATABASE FOUNDATION                   │
│  identity | platform (RBAC, entitlements, notifications,     │
│  audit) | knowledge | service schemas | dobot (future)       │
└──────────────────────────────────────────────────────────────┘
```

DoBot’s future placement is inside this model: its interfaces call the platform and services through authorised tools, while its memory and operational data remain in the isolated future DoBot schema. Full integration details are in `docs/PLATFORM-AND-SERVICE-INTEGRATION.md`.

---

## 9. Security and data protection

Security is part of every stage. The planned controls include:

- Central authentication with strong credential storage, optional and required MFA by risk, secure sessions and recovery.
- Authorisation based on roles, permissions and service entitlements, with least privilege.
- Encryption in transit and at rest, with managed key/secret handling.
- Input validation, output encoding, parameterised queries and protection against common web application weaknesses.
- Protected administrative access, separation of duties, audit and monitored privileged access.
- Secret management outside repositories, with no private keys, passwords or sensitive member data committed to source control.
- Secure dependency and supply-chain practices, security testing and timely patching.
- Backup, restore testing, disaster recovery and data retention processes.
- Privacy by design: data minimisation, purpose limitation, consent, retention, erasure and data-subject request processes where applicable.
- Audit logs that are useful without collecting unnecessary sensitive data.
- Incident detection, response, containment, recovery and notification processes as required by law and policy.
- Regular security review, penetration testing and security exercise as the platform matures.

The platform will never claim to be completely hack-proof. Security is a layered, continuous process with residual risk accepted and documented by responsible owners. Full controls, threat considerations and limitations are in `docs/SECURITY-AND-DATA-PROTECTION.md`.

**Approval gates:** no live DNS, production database changes, live payments, destructive operations or deployments without explicit approval.

---

## 10. Development phases and implementation order

The approved sequence is:

| Stage | Focus | Current status |
|---|---|---|
| Stage 1 | Master blueprint, technical documentation and development roadmap | In preparation for review |
| Stage 2 | Official DOTGROUP homepage at `dotgroup.top` | Not started |
| Stage 3 | DoSpace at `dospace.dotgroup.top`, using the central identity and database foundation | Not started |
| Stage 4 | Do Web at `doweb.dotgroup.top`, on the same foundation | Not started |
| Stage 5 | Remaining services according to the master blueprint | Not started |
| Stage 6 | Full DoBot development using the documented architecture | Not started |

Stage 1 is complete for review when the document set is consistent, the open decisions are accepted or revised, and the user approves proceeding to Stage 2. Stage 2 must be tested and approved before Stage 3 begins. Stage 3 must be tested and approved before Stage 4 begins.

The detailed roadmap, exit criteria, testing approach, risks and approval gates are in `docs/DEVELOPMENT-ROADMAP.md`.

---

## Open decisions for review

1. Confirm or revise the proposed mission and motto.
2. Confirm or revise the working product scope for DoSpace, Do Web, DoHost and any service whose name alone does not define its purpose.
3. Approve the proposed infrastructure hostnames, including `auth.dotgroup.top`, `api.dotgroup.top`, `platform.dotgroup.top`, `status.dotgroup.top` and `docs.dotgroup.top`.
4. Confirm the reference database direction (managed PostgreSQL) or request an alternative.
5. Confirm the proposed Stage 5 service order and any dependencies.
6. Decide how homepage login/registration entry points behave before the central identity service is available.
7. Provide the original DOTGROUP logo asset for final branding.
8. Confirm whether any additional services, domains or partner integrations are in scope for Stage 1 review.
9. Confirm geographical data sources, licenses and the first import scope for the location system.

---

## Approval and next step

This Stage 1 package is ready for review. It is not a deployment and contains no live configuration. If approved, the next step is Stage 2: build and test the official homepage at `dotgroup.top`, using the brand direction, planned subdomain map and security baseline, while keeping DoBot and the remaining services at documentation and integration-point stage.
