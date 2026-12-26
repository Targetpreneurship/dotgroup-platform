# Central Database Design

**Status:** Design only. No database, migration, schema change or data has been created.

**Purpose:** Define one central database foundation for the DOTGROUP ecosystem, with one shared member identity, clear service boundaries, strong security and a path for future expansion.

**Reference direction:** A managed PostgreSQL foundation is proposed because it supports relational integrity, transactional consistency, Row Level Security, JSON metadata, mature operational tooling and a large ecosystem. The hosting model and vendor are not decided in Stage 1.

---

## 1. Design goals

1. **One shared member identity.** Every service uses the same central member record and identifier.
2. **One registration and authentication path.** Services do not create separate member credential stores.
3. **Clear data ownership.** Each service owns its domain data; central identity and platform data are controlled by the platform.
4. **Integrity and consistency.** Primary keys, foreign keys, uniqueness, checks and transactions protect important relationships.
5. **Least privilege.** Database roles and Row Level Security limit what each service and user can access.
6. **Auditability.** Sensitive and administrative actions are recorded without unnecessary personal data.
7. **Privacy by design.** Collect only what is needed, classify data, apply retention and support access/erasure requests where applicable.
8. **Growth without rebuild.** New services, tables, indexes, partitions and read paths can be added through controlled migrations.
9. **Reliability.** Backups, restore testing, monitoring and recovery are part of the foundation, not afterthoughts.
10. **Explicit boundaries.** Cross-service access uses approved APIs, views, events or narrowly scoped database roles, not direct casual access.

---

## 2. Logical model and schema layout

The foundation is planned as **one logical database** with separate schemas. A separate database per service is not the intended model. Schemas provide naming, ownership, permission and migration boundaries while keeping the member identity and platform data coherent.

Proposed schema map:

| Schema | Responsibility | Contains |
|---|---|---|
| `identity` | Central member identity and authentication data | Members, contact identities, credentials, MFA methods, sessions, consents, shared profiles |
| `platform` | Platform-wide access, entitlements, notifications, audit and events | Roles, permissions, member roles, service entitlements, notifications, audit events, outbox events, applications/service accounts |
| `knowledge` | Organisational knowledge and content | Categories, articles, article versions, publication state, metadata |
| `dospace` | DoSpace domain data | Spaces, memberships, assets and related DoSpace entities |
| `doweb` | Do Web domain data | Sites, content models, publication/deployment records and related Do Web entities |
| `dochat` | DoChat domain data | Conversations, participants, messages and attachment metadata |
| `docommunity` | DoCommunity domain data | Groups, memberships, posts, comments, moderation records |
| `dolearn` | DoLearn domain data | Courses, modules, lessons, enrollments, progress and assessments |
| `tv` | DOTGROUP TV domain data | Channels/programmes, media metadata, playback and related records |
| `docart` | DOCART domain data | Artists/sellers, artworks, listings, transactions where enabled and moderation records |
| `dohost` | DoHost domain data | Hosting accounts, plans, resources, usage/deployment records and related data |
| `dobot` | Future DoBot data | Assistant definitions, conversations, messages, memory, tool calls, evaluations and policy records. Not created or used in Stage 1. |
| `geo` | Geographical location data | Countries, administrative division types, administrative divisions, places, data sources, verification and import history. See `docs/GEOGRAPHICAL-LOCATION-SYSTEM.md`. |

Service schemas are created when each service reaches its build stage. The schema names are planning names and may be refined during implementation. The central identity and platform schemas are the long-lived foundation.

### Physical and operational topology

Proposed starting point:

- One managed PostgreSQL primary instance for the foundation.
- Automated backups and point-in-time recovery, subject to the chosen hosting provider and approved configuration.
- Read replicas later if read volume requires them.
- Connection pooling and a single application data-access layer per service.
- Private networking for database access; no public database endpoint.
- Encryption in transit and at rest, subject to the hosting platform.
- Separate development, staging and production environments.
- Versioned migrations and a documented rollback/expand-contract process.

If DoBot’s data volume, isolation or regulatory needs later require a separate logical or physical database, the member identifier and integration contracts remain stable. A later separation should be an explicit architecture decision, not an accidental split.

---

## 3. Core identity model

The central identity is the reference for the ecosystem.

### 3.1 `identity.members`

Represents a member account.

Planned key fields:

| Field | Purpose |
|---|---|
| `id` | Stable internal/public identifier, preferably UUID. Never reuse identifiers. |
| `handle` | Unique public handle where used, normalised and reserved appropriately. |
| `display_name` | Shared display name; service-specific presentation may extend it. |
| `status` | Pending, active, suspended, closed or another explicitly defined state. |
| `locale` / `timezone` | User preferences used by services. |
| `created_at` / `updated_at` | Audit and lifecycle timestamps. |
| `closed_at` | Closure/erasure workflow state, where used. |

Design notes:

- A member is an account, not automatically a person in every possible context. Future models for businesses, organisations or household accounts must be explicit and must not silently break the one-account-per-member assumption.
- Display name and handle are mutable; the stable identifier is not.
- The identity service owns this table. Member-facing services should not modify identity lifecycle fields.

### 3.1a Geographical location system

The central database also includes a reusable worldwide cascading geographical location system for registration and all services. It is documented in detail in `docs/GEOGRAPHICAL-LOCATION-SYSTEM.md`. Summary:

- Countries, administrative division types, administrative divisions, places, data sources, verification history and import runs.
- Every administrative division has a unique identifier and a parent relationship where applicable.
- Member profiles store country ID, deepest administrative division ID, optional place ID, location path and verification metadata.
- Different countries can have different administrative depths; structures are data-driven, not hard-coded.
- No geographical dataset is imported in Stage 1; worldwide coverage is not claimed.

---

### 3.2 Contact identities

`identity.member_identities` supports one or more verified contact methods, such as email or phone.

Planned fields: identity type, normalised value, display value, primary flag, verification state, verification timestamps and revocation/disabled state.

Rules:

- Normalise values before uniqueness checks.
- One primary contact of a supported type where the product requires it.
- A contact value should not be reused across multiple active members without an explicit, audited merge process.
- Verification is required for the account recovery and security model chosen for the product.
- Do not store more contact data than necessary.

### 3.3 Credentials

Credentials are kept in the identity schema, ideally in a dedicated table or tightly controlled area.

Planned fields: member reference, password hash, algorithm/parameters, updated timestamp, disabled state and related metadata.

Rules:

- Store only a strong one-way password hash. Never store plaintext or reversible passwords.
- Use a current adaptive hashing algorithm and appropriate parameters, reviewed as technology changes.
- Do not expose password hashes to application services or logs.
- Credential rotation, reset and lockout policies are part of the authentication design.
- Password reset tokens, if used, are single-purpose, short-lived, stored hashed and invalidated after use.
- MFA methods are separate from passwords and have their own verification and recovery rules.

### 3.4 Sessions and authentication artifacts

`identity.sessions` or equivalent records represent login sessions and authentication events.

Planned fields: session/identifier, member reference, token hash, issuer/client, device/context metadata, creation and expiry timestamps, last-seen timestamp, revocation state and revocation reason.

Rules:

- Store token hashes, not raw bearer tokens, where the architecture permits.
- Use secure, httpOnly and appropriately scoped cookies or token storage according to the client.
- Support logout everywhere, session revocation and device/session review.
- Expire sessions according to risk and product requirements.
- Do not rely on a single static secret or long-lived credential for browser sessions.
- Authentication events are audited without storing secrets.

### 3.5 MFA and recovery

MFA methods, recovery codes and recovery workflows belong to the identity schema. They must support:

- Enrollment, confirmation and disabling.
- Multiple methods where appropriate.
- Clear recovery rules that do not weaken account security.
- Audit and rate limiting.
- A documented recovery path for lost devices, with escalation where required.

### 3.6 Consent and profile

`identity.member_consents` records purpose, policy version, granted/revoked state and timestamps. Consent records must support the product’s legal and privacy review.

`identity.member_profiles` holds shared profile basics, such as display name, avatar reference, biography, preferred language/timezone and accessibility preferences where relevant. Sensitive or service-specific details belong in the relevant service schema.

---

## 4. Platform access and administration

### 4.1 Roles and permissions

`platform.roles` and `platform.permissions` provide a role-based access layer, with scopes where needed.

Planned relationships:

- Roles contain permissions.
- Members receive roles, optionally scoped to a service, organisation or other explicit scope.
- Permissions describe capabilities such as “member read own profile”, “service content moderate” or “admin entitlement grant”.
- System roles are distinguished from custom roles.
- Role/permission changes are audited.
- Default access is denied unless explicitly granted.

Scopes matter: a global administrator is not automatically entitled to every service’s private data, and a service administrator is not automatically a global administrator. Scope must be explicit.

### 4.2 Service entitlements

`platform.service_entitlements` records whether a member may use a service and under what state.

Planned fields: member reference, service key, status, granted-by reference, grant/expiry timestamps and metadata.

Rules:

- Entitlement is not the same as authentication. A logged-in member may not be authorised for every service.
- Entitlements can be granted, revoked or expire according to product and commercial rules.
- Services check entitlements through the platform, not by reading another service’s private tables.
- Administrative changes require audit and, where appropriate, approval.
- Free/trial/pro access states must be explicit and testable.

### 4.3 Applications and service accounts

`platform.applications` and related records describe OAuth/client applications, redirect/allowed origins where applicable, and service accounts or machine identities. These support secure delegation between services and approved clients without sharing member passwords.

Rules:

- Client credentials are stored and managed securely.
- Scopes are minimal and purpose-specific.
- Service-to-service calls are authenticated and authorised.
- Token lifetimes, refresh and revocation are defined.
- Public clients must not hold confidential client secrets.

### 4.4 Notifications

`platform.notifications` stores shared notifications for members. Notification preferences are separate.

Rules:

- Notifications are owned by the platform but requested or triggered by services through approved events/APIs.
- The member controls channels and preferences where the product allows.
- Notification payloads must not contain unnecessary sensitive data.
- Delivery status and failures are tracked.
- Security and transactional messages may have mandatory channels subject to policy.

### 4.5 Audit

`platform.audit_events` is an append-only audit record for security and administrative events.

Planned fields: event id, timestamp, actor type/identifier, action, target type/identifier, outcome, request/correlation identifier, limited context metadata and any required source.

Rules:

- Do not update or delete audit records through normal application paths.
- Record authentication, authorisation failures where appropriate, administrative actions, entitlement changes, sensitive data access and moderation actions according to policy.
- Avoid storing secrets, full payment data or unnecessary personal data.
- Access to audit data is restricted and itself audited.
- Retention and legal requirements are defined.
- Ordering and volume are considered; high-volume security events may need a dedicated operational stream.

### 4.6 Integration events

`platform.outbox_events` supports reliable event publication from database transactions.

Planned fields: event id, aggregate type/identifier, event type, payload, creation time, availability time, attempt count, last error and publication state.

Rules:

- Write domain changes and their outbox entries in one transaction where possible.
- Consumers must be idempotent because delivery is at-least-once in many designs.
- Define event schemas, versioning and compatibility rules.
- Use dead-letter/replay processes for failed consumers.
- Do not use the outbox as a substitute for a service’s own authoritative data.

Example event types, to be confirmed:

- `member.registered`
- `member.verified`
- `member.updated`
- `entitlement.granted`
- `entitlement.revoked`
- `notification.requested`
- `audit.recorded`
- DoBot-specific events only after the DoBot architecture is approved.

---

## 5. Knowledge model

The `knowledge` schema holds organisational knowledge used by services and, later, by DoBot.

Planned entities:

- Knowledge categories and hierarchy.
- Articles/records with title, summary, body or content reference, status, author, owner and publication state.
- Version history for review and rollback.
- Metadata for audience, service relevance, sensitivity and review dates.
- Links/relations between knowledge items.

Rules:

- Only approved/published content should be used in user-facing or DoBot responses, subject to the final retrieval design.
- Authorship and review are tracked.
- Sensitive knowledge is restricted by role/scope and audited.
- Content changes are versioned where rollback or audit is required.
- DoBot memory is distinct from organisational knowledge; memory is member-specific and consent-aware.

---

## 6. Service-specific starter inventory

These are starter entity ideas, not a complete schema. Each service will define its final entities during its build stage, while preserving the central member reference and data-boundary rules.

| Service | Starter entities / considerations | Notes |
|---|---|---|
| DoSpace | Spaces/workspaces, space memberships, assets/content references, preferences and activity metadata. | Member profile remains central; DoSpace owns workspace-specific data. |
| Do Web | Sites/projects, content/page models, templates, publication targets and deployment records. | Domain/hosting relationships may need coordination with DoHost; define ownership before build. |
| DoChat | Conversations, participants, messages, read state and attachment metadata. | Large message/media data should use appropriate storage; database rows should be efficient and paginated. |
| DoCommunity | Groups, memberships, posts, comments, reactions, reports and moderation actions. | Moderation and audit are important; abuse handling must be defined. |
| DoLearn | Courses, modules, lessons, enrollments, progress, assessments and attempts. | Completion/assessment rules must be explicit; avoid trusting client-only progress for certificates. |
| DOTGROUP TV | Channels/programmes, content metadata, playback records and related state. | Media storage/licensing and playback rights are separate concerns requiring review. |
| DOCART | Artists/sellers, artworks, listings, orders/transactions where enabled and moderation records. | Payments and financial data are out of scope until explicitly approved. |
| DoHost | Hosting accounts, plans, resources, usage/deployment records and related state. | Billing/payments are out of scope until explicitly approved. Infrastructure access requires strong security. |
| DoBot (future) | Assistant definitions, conversations, messages, memory items, tool calls, evaluations and policy/guardrail events. | Isolated schema; member consent, retention and deletion rules apply; no secrets in prompts/logs. |

Service schemas should include:

- A clear owner and data classification.
- Central `member_id` references where member-related.
- Foreign keys and constraints where appropriate.
- Indexes for actual access patterns, not every hypothetical query.
- Pagination and efficient listing strategies.
- Audit or event hooks where the data is sensitive or consequential.
- A migration plan and rollback/recovery path.

---

## 7. Relationships and integrity

- Use stable identifiers, preferably UUIDs, for public-facing or cross-service references.
- Use database foreign keys for relationships that must be preserved.
- Decide cascade behaviour explicitly: restrict where deletion would orphan important records; use controlled deactivation/closure where possible.
- Prefer status/timestamp fields over destructive deletion when history or audit is required, subject to legal/erasure requirements.
- Enforce uniqueness for normalized contact values, active role assignments where appropriate, active entitlements per member/service, and other business rules.
- Use check constraints for states, dates and required fields.
- Use transactions for multi-table changes that must remain consistent.
- Use idempotency keys for request/event handlers where retries are possible.
- Avoid storing the same authoritative fact in multiple services. If duplication is unavoidable for performance, define the source of truth and synchronization behavior.
- Timestamps should include timezone information and be generated consistently.

---

## 8. Row Level Security and database access

Row Level Security (RLS) is planned as defence in depth for member-scoped data in supporting databases. It is not a replacement for application-level authorisation, service-level ownership checks or careful role design.

### 8.1 Access model

- The browser/user never connects directly to the database.
- Each service uses a narrowly scoped database role for its schema.
- The identity/authentication service uses a narrowly scoped role for identity operations.
- Administrative access uses separate privileged roles, MFA-protected access and audit.
- Table owners and superusers can bypass RLS unless specifically configured; therefore, application roles should not be table owners, and RLS should be forced where appropriate.
- Session context must be set server-side per transaction after authentication. Client input must not control the database role or session identifier.
- Connection pooling requires careful handling of transaction-local settings so one request’s identity does not leak to another.

### 8.2 Example policy pattern

The following is illustrative, not production SQL:

```sql
ALTER TABLE identity.member_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE identity.member_profiles FORCE ROW LEVEL SECURITY;

CREATE POLICY member_profiles_self_read
  ON identity.member_profiles
  FOR SELECT
  TO app_member
  USING (
    member_id = NULLIF(current_setting('app.member_id', true), '')::uuid
  );
```

The application would set a transaction-local identity value, for example `SET LOCAL app.member_id = '<server-validated-member-id>'`, before querying member-scoped data. An empty or missing value yields no rows in this example. Separate policies would be required for inserts/updates/deletes, and additional roles/policies would be needed for the identity service, administrators and administrative reporting.

Important cautions:

- Policies must be tested for both allowed and denied cases, including missing/empty session context and cross-member access.
- RLS policies can be subtle; use database roles, schema separation and tests together.
- Do not rely on RLS alone for sensitive business rules; enforce them in the service and, where appropriate, in database constraints/views.
- Credentials and other highly sensitive data may be better isolated in dedicated tables or services with narrower access than exposed through general RLS policies.
- Administrative access should be explicit, time-bound where appropriate and audited.

---

## 9. Data ownership and access matrix

Proposed access boundaries:

| Data domain | Owner | Typical readers | Typical writers | Boundary rule |
|---|---|---|---|---|
| Member identity and credentials | Identity service | Identity service; member for own data; authorised admin/security roles | Identity service; member for allowed profile/consent actions | No service stores member passwords or creates a separate credential store. |
| Shared profile | Identity/member profile service | Member; services for approved profile fields; authorised admin | Member for allowed fields; platform for controlled updates | Services read through approved APIs/views; they do not overwrite central profile facts. |
| Roles, permissions and entitlements | Platform | Platform; services for authorization decisions; authorised admin | Platform/admin with audit | Services check entitlements; they do not grant themselves new entitlements. |
| Notifications | Platform | Member; platform; authorised service triggers | Platform/service via approved API/event | Services request notifications; they do not write another service’s private data. |
| Audit events | Platform/security | Security/admin/specified auditors | Authorized services/systems | Append-only where possible; no normal user or service writes. |
| Organisational knowledge | Knowledge owner | Services; DoBot where approved; authorised staff | Knowledge authors/publishers | Access controls and publication state apply. |
| Service data | Owning service | Owning service; member for own data; authorised admin/support | Owning service; member for allowed actions | No cross-schema writes; cross-service reads via approved interfaces. |
| DoBot memory/operations (future) | DoBot | DoBot; member for own memory where applicable; authorised admin/security | DoBot with consent/permissions; member for deletion/editing where supported | Isolated schema; no secrets; retention and deletion rules apply. |
| Media/files | Media/storage owner | Services/member for authorized assets | Upload/content owner | Store metadata in the relevant schema; large binaries in object/media storage with safe references. |

---

## 10. Events, consistency and integration

- Use synchronous requests when the user needs an immediate result.
- Use asynchronous events for state changes, notifications and downstream updates.
- Transactional outbox patterns help ensure that a committed database change can reliably publish an event.
- Consumers should handle duplicates, out-of-order events where possible and failures with retries, backoff and dead-letter handling.
- Event schemas need ownership, versioning and compatibility rules.
- Cross-service consistency is eventually consistent unless a specific workflow requires stronger guarantees; those exceptions must be designed explicitly.
- DoBot, when built, should consume approved events and call service APIs through authorised tools. It should not bypass service permissions by writing directly to service schemas.

---

## 11. Migrations, growth and operations

### 11.1 Migration discipline

- Use versioned, reviewed migrations.
- Prefer expand/contract changes: add new structures, backfill/transition, then remove old structures only when safe.
- Test migrations on representative data and have a rollback/recovery plan.
- Avoid destructive changes without review and approval.
- Keep schema changes separate from application releases where necessary, using compatibility windows.
- Do not use production databases for development or untested migrations.

### 11.2 Adding a new service

1. Define the service’s data ownership, privacy classification and member relationships.
2. Create/approve its schema and migrations.
3. Define database roles, RLS policies where applicable and access paths.
4. Implement API/event contracts and entitlement checks.
5. Add audit/events for sensitive actions.
6. Test cross-service access, failure cases, migration/rollback and performance.
7. Document the service’s data boundary and operational ownership.

### 11.3 Scaling and future expansion

- Index for real query patterns; add indexes deliberately and monitor write impact.
- Partition large time-series/event/message tables later if needed.
- Use read replicas for read scaling after load assessment.
- Archive or purge data according to retention and legal requirements.
- Consider separate logical databases for very large or highly regulated workloads only after an explicit architecture decision.
- Preserve stable member identifiers and contracts across changes.
- Revisit the foundation when service growth, regulatory needs or performance requirements justify it; do not rebuild simply to add a service.

---

## 12. Backup, recovery and retention

Planned controls:

- Automated backups with encryption and restricted access.
- Point-in-time recovery where the hosting platform supports it.
- Regular restore tests, not just backup success checks.
- Defined recovery time and recovery point objectives to be approved by the responsible owners.
- Retention rules for operational data, audit data and personal data, subject to legal requirements.
- Secure deletion/erasure workflows that account for backups where legally/operationally required.
- Access to backups restricted, logged and monitored.
- A documented disaster recovery plan and periodic exercises.

Retention and recovery targets are decisions for the product, legal/privacy and operations owners. They should not be invented silently.

---

## 13. Privacy and data protection

- Apply data minimisation: collect and store only what the service needs.
- Classify data by sensitivity, including identity, contact, authentication, financial (future), content and DoBot memory data.
- Limit access by role, scope and purpose.
- Use consent and policy versions where required.
- Support access, correction and erasure requests through a defined process, subject to legal retention and security obligations.
- Review third-party processors, data locations and cross-border transfers where applicable.
- Do not put secrets, full credentials or unnecessary sensitive data in database metadata, logs or event payloads.
- Coordinate legal/privacy review before launch and whenever data use changes.

---

## 14. What Stage 1 does not do

- No database server is provisioned.
- No SQL migrations or schema changes are applied.
- No data is migrated or seeded.
- No Row Level Security policies are deployed.
- No DoBot schema is created.
- No production or staging environment is configured.

The next technical step, after approval, is to confirm the hosting/reference approach and then build the identity/platform foundation as part of the first consumer service stage, with migrations, role tests, RLS tests and backup/restore verification.

---

## 15. Open decisions

1. Confirm managed PostgreSQL as the reference database direction.
2. Confirm the hosting model, region/residency requirements and backup/recovery objectives.
3. Confirm whether DoBot will initially share the same database foundation or later receive a separate logical/physical database.
4. Confirm the final service schema names and starter entities.
5. Confirm authentication methods (email/phone, password/passkeys, MFA requirements) with the product and legal/security review.
6. Confirm audit retention, data retention and erasure rules.
7. Confirm which service-specific data is considered sensitive and requires extra controls.
