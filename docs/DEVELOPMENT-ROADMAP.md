# DOTGROUP Development Roadmap

**Status:** Stage 1 documentation is prepared for review. No application code, database migration, DNS record, deployment, payment or production change has been made.

**Sequence:** Stage 1 blueprint → Stage 2 homepage → Stage 3 DoSpace/foundation → Stage 4 Do Web → Stage 5 remaining services → Stage 6 full DoBot.

---

## 1. Operating rules

The project follows this order:

**PLAN → BUILD → TEST → FIX → VERIFY → COMMIT → PUSH → REPORT**

Additional rules:

- Work directly inside the `dotgroup-platform` repository.
- Keep the repository organised and documented.
- Do not modify, delete or copy over previous projects or repositories.
- Do not redesign completed work without a genuine reason.
- Do not create separate registration systems for each service.
- Do not build the complete DoBot now; document architecture and integration points only.
- Do not configure live DNS, production databases, live payments or destructive operations without explicit approval.
- Do not claim a system is deployed when it has only been created locally or pushed to GitHub.
- Do not claim the system is completely hack-proof.
- Never expose private keys, passwords or sensitive member information.
- A build/test result must be supported by an actual tool result before it is reported as passed.
- Deployment is separate from creation, commit and push.

---

## 2. Stage 1 — Master Blueprint and technical documentation

**Objective:** Define the DOTGROUP ecosystem, its central platform and database direction, shared identity, administration, future DoBot architecture, integration model, security approach and exact development sequence.

**Deliverables:**

- `docs/DOTGROUP-MASTER-BLUEPRINT.md` — identity/organisation, domain strategy, database summary, registration/identity, administration, DoBot summary, integration, security and roadmap summary.
- `docs/DOMAIN-AND-SERVICE-MAP.md` — planned service and infrastructure hostnames, working scopes, naming rules, DNS/TLS governance and open decisions.
- `docs/CENTRAL-DATABASE-DESIGN.md` — schema layout, core identity/platform tables, data ownership, Row Level Security design, events, service starter inventory, migrations, backup/retention and growth path.
- `docs/DOBOT-FUTURE-ARCHITECTURE.md` — one unified DoBot, eight specialised assistants, memory, knowledge, tools, guardrails, future data model, integration points and Stage 6 readiness.
- `docs/SECURITY-AND-DATA-PROTECTION.md` — authentication, authorization, data protection, administrative security, audit, resilience, incident response, stage-specific security and assurance.
- `docs/PLATFORM-AND-SERVICE-INTEGRATION.md` — platform layers, API/event patterns, data ownership, integration flows, contracts, operations and DoBot integration points.
- `docs/DEVELOPMENT-ROADMAP.md` — this document.
- `README.md` — repository overview, document index and current status.

**Exit criteria:**

- The document set is consistent with the requested sequence and guiding principles.
- The domain map contains all planned service hostnames and clearly marks infrastructure/proposed names.
- The database design explains one central foundation, shared member identity, service data boundaries, security and expansion.
- DoBot is documented as one system with eight assistants, not eight independent bots.
- Security and privacy requirements are present without absolute-security claims.
- The roadmap states the exact stage sequence and approval gates.
- Open decisions are listed for user review.
- No code, DNS, deployment, payment or production database action has been taken.

**Current status:** In preparation for review. The next action is user review/approval, then Stage 2.

---

## 3. Stage 2 — Official DOTGROUP homepage

**Objective:** Build and test the official homepage at `dotgroup.top` with the DOTGROUP brand, blue/white/red styling, modern mobile-first design, animations, a rotating logo loading screen and clear entry points to the central identity experience.

**Required content and features:**

- Professional header and navigation.
- DOTGROUP branding.
- Official globe-and-arrow logo; the original asset is not yet supplied. Prepare a placeholder location and request the original before final branding. Do not distort the original logo.
- Attractive animated hero section.
- Mission and motto (proposed wording to be confirmed).
- About DOTGROUP.
- Services and platform introduction.
- DoSpace introduction.
- Do Web introduction.
- DOTGROUP TV introduction.
- Announcements.
- Contact information.
- Footer.
- Login and registration entry points.
- Blue, white and red branding.
- Modern, professional, mobile-first and responsive design.
- Attractive animations and smooth transitions.
- Rotating logo loading screen.

**Implementation notes:**

- A lightweight, accessible responsive site is the recommended baseline unless the user prefers a different stack. The final technology choice should be documented before build.
- The homepage must not create a separate registration system. Login/registration entry points must lead to the central identity experience. If that experience is not yet available, present the entry points as planned/coming soon rather than building a local account form.
- Announcements and contact details require content from the user/owners; placeholders must be clearly marked until supplied.
- The original logo must be supplied before final branding. A placeholder is not a substitute for the official asset.
- Reduced-motion preferences must be respected; animations must not block access or content.
- The loading screen should be purposeful, accessible and not an unnecessary barrier.
- No live DNS or production deployment without approval. Local/preview testing is allowed.
- Security basics: HTTPS in any deployed environment, security headers, safe form handling, no secrets, dependency hygiene and privacy-respecting analytics only with approval.

**Testing and exit criteria:**

- Content review: mission/motto, services, DoSpace/Do Web/DOTGROUP TV descriptions, announcements, contact and footer are approved or marked as placeholders.
- Brand review: colours, typography, logo placeholder/asset and loading screen are approved.
- Functional testing: navigation, links, responsive layouts at mobile/tablet/desktop, keyboard navigation, focus states, screen-reader checks, reduced motion and loading behavior.
- Performance/accessibility baseline: page weight, layout stability, contrast, touch targets and semantic structure.
- No broken links or placeholder content presented as final without notice.
- Deployment approval obtained before any live DNS/production deployment.
- Report what was built, tested and verified, and what remains placeholder.

**Approval gate:** homepage content/design and test results; separate approval for live deployment/DNS.

---

## 4. Stage 3 — DoSpace and the central foundation

**Objective:** Build the central identity/database foundation baseline and DoSpace at `dospace.dotgroup.top`, using the shared member identity and central database architecture.

**Why this stage includes the foundation:** DoSpace is the first planned consumer service and is the appropriate place to establish and prove the central identity, database and integration baseline before Do Web and later services.

**Scope:**

- Central identity/registration/authentication baseline: one registration, central member record, credentials, sessions, MFA/recovery direction, consent and profile basics.
- Central database foundation: schema design/migrations, roles, data ownership, Row Level Security tests, audit/events, backup/restore approach.
- Platform foundations needed for the first service: authorization/entitlements, notifications direction, configuration/feature flags and observability.
- DoSpace member workspace: authenticated experience, profile, workspace/space concepts and core service-specific features as defined in Stage 1/3 product scope.
- Integration with the homepage login/registration entry points.
- Security, privacy, accessibility, performance and responsive testing.
- Documentation of the data boundary and operational runbook.

**Exit criteria:**

- One member identity works across the homepage and DoSpace without a separate registration flow.
- Database schema/migrations are reviewed, tested and documented; role/RLS/authorization tests pass for intended and denied access.
- Backup/restore procedure is demonstrated or explicitly scheduled with an owner.
- Core DoSpace journeys work on mobile and desktop.
- Security/privacy/accessibility checks are complete or any residual risks are accepted by the responsible owner.
- Deployment/DNS approval is obtained before any live environment.

**Approval gate:** foundation/DoSpace review; separate approval for DNS/production data/deployment.

---

## 5. Stage 4 — Do Web

**Objective:** Build Do Web at `doweb.dotgroup.top` after DoSpace is completed, tested and approved, using the same central identity, platform and database foundation.

**Scope:**

- Do Web product scope as confirmed/defined for the service.
- Integration with central identity, entitlements, notifications and approved platform services.
- Do Web-specific data schema, permissions and data boundaries.
- Publishing/deployment/content risks addressed where relevant.
- Consistent member experience and admin/support needs.
- Security, accessibility, performance and responsive testing.
- Documentation and operational ownership.

**Exit criteria:**

- Do Web is built and tested on the established foundation.
- Core journeys and cross-service identity/entitlements work as designed.
- Security/privacy/accessibility/performance checks are complete or residual risks are accepted.
- DoSpace approval is recorded before Do Web build work begins.
- Deployment approval is obtained before any live environment.

**Approval gate:** Do Web review; separate approval for DNS/production deployment.

---

## 6. Stage 5 — Remaining services

**Objective:** Continue developing the remaining services according to the master blueprint and the approved foundation.

The proposed order is a planning choice, not a commitment. It should be confirmed before Stage 5 begins.

| Proposed order | Service | Focus / considerations |
|---|---|---|
| 5.1 | DoChat | Messaging/chat; real-time or near-real-time behavior, media, moderation, notifications and privacy. |
| 5.2 | DoCommunity | Communities/groups/discussion; membership, roles, moderation, reporting and abuse handling. |
| 5.3 | DoLearn | Courses/learning; progress, assessments, certificates/access rules and content authoring. |
| 5.4 | DOTGROUP TV | Video/content; media storage/licensing/playback, DRM/streaming considerations and content rights. |
| 5.5 | DOCART | Art/creative marketplace; listings, artist/seller flows, moderation and payments/financial review if enabled. |
| 5.6 | DoHost | Hosting/infrastructure services; resource/model complexity, operational/security risks and billing/payment review if enabled. |

Each service:

- Uses the central identity and approved platform foundation.
- Defines its own data schema, ownership, permissions and retention.
- Is built/tested/approved before the next service where the sequence is followed.
- Receives service-specific security/privacy/accessibility/performance review.
- Requires separate approval for payments, production data, DNS or other gated actions.

Services may be grouped or reordered if there is a genuine dependency or operational reason. The final order should be recorded in an updated roadmap.

---

## 7. Stage 6 — Full DoBot

**Objective:** After the platform foundation and priority services are established, begin full DoBot development using the architecture in this roadmap and `docs/DOBOT-FUTURE-ARCHITECTURE.md`.

**Do not begin DoBot build work now.** Stage 1 and Stage 6 documentation are preparation.

Indicative Stage 6 sequence:

1. Confirm scope, assistants, languages, success measures and pilot boundaries.
2. Define integration contracts, data model, retention, security and evaluation approach.
3. Build/validate the orchestration, assistant registry and approved integration foundation.
4. Implement a small pilot with strong guardrails.
5. Test safety, access, privacy, reliability and user experience.
6. Expand incrementally under approval.

DoBot remains one unified system with specialised assistants. Financial/wallet actions, autonomous transactions and high-impact changes require separate approval and a full risk/compliance design. No model provider, vendor or cost target is committed at this stage.

**Approval gate:** DoBot scope/pilot approval; separate approvals for financial actions, production rollout and any high-impact capability.

---

## 8. Cross-stage quality, security and delivery

**Testing baseline:**

- Unit and integration tests for business rules.
- End-to-end tests for critical member journeys.
- Cross-service authorization/identity tests.
- Responsive/mobile testing and keyboard/screen-reader accessibility checks.
- Performance and resilience checks appropriate to the service.
- Database migration/rollback and backup/restore tests where applicable.
- Security testing proportionate to risk, including negative authorization tests and dependency/vulnerability checks.
- Content/link checks and release verification.

**Definition of done for a completed stage:**

- Work is implemented, not only described.
- Tests/verification have been run and results are reported accurately.
- Documentation is updated.
- Security/privacy/accessibility review is complete or risks are explicitly accepted.
- No secrets or sensitive data are exposed.
- Changes are committed and pushed when the workflow requires it.
- Deployment is separate and only done with approval.
- The final report distinguishes local build/test from pushed code and from live deployment.

**Repository and commit practice:**

- Keep the repository organised with clear documentation and avoid mixing unrelated changes.
- Commit with meaningful messages.
- Push only when the user’s workflow/approval requires it.
- Do not force-push or rewrite history without approval.
- Do not deploy merely because code was committed or pushed.

---

## 9. Approval gates and change control

| Gate | When | Required before proceeding |
|---|---|---|
| Stage 1 review/approval | After this document set | User review/acceptance of scope, decisions and roadmap. |
| Stage 2 content/design approval | Before final homepage branding/content | Approval of mission/motto, service descriptions, logo placeholder/original asset plan and content placeholders. |
| Stage 2 deployment | Before live DNS/production deployment | Explicit approval for DNS/deployment and security/operational readiness. |
| Stage 3 foundation/DoSpace approval | Before Do Web begins | Central identity/database review, DoSpace test results, security/privacy/accessibility outcomes. |
| Stage 3 deployment | Before live DNS/production data | Explicit approval for DNS/production environment/data. |
| Stage 4 DoSpace approval and Do Web review | Before Do Web build/deployment | Recorded DoSpace approval and Do Web review/security outcomes. |
| Stage 5 service gates | Before each remaining service or group | Confirmed order/scope, foundation readiness, security/privacy/accessibility results and any gated approvals. |
| Stage 6 DoBot pilot/expansion | Before DoBot build/rollout | Approved scope, integration/security/evaluation plan and pilot boundaries. |
| Live payments / production database / destructive operations | Any time | Explicit approval, risk assessment and recovery/rollback plan. |

DNS, live payments, production database changes and destructive operations are separate approval gates even when a stage is otherwise approved.

---

## 10. Risks, assumptions and open decisions

**Risks:**

- Service names may not fully define product scope; working assumptions need confirmation.
- The original logo and brand assets are not yet supplied.
- Central authentication/database infrastructure is not yet built.
- Hosting, vendor/provider and deployment model are not decided.
- Announcements and contact content need owner input.
- Stage 5 service order and dependencies need confirmation.
- DoBot scope, model/provider strategy, memory rules and financial boundaries are unresolved.
- Payments/financial features, media licensing and hosting/infrastructure carry additional regulatory/operational review needs.
- Timelines are not committed; capacity, dependencies and approval gates affect delivery.

**Assumptions:**

- One main domain and subdomains under `dotgroup.top`.
- One central identity and one shared database foundation.
- DoBot is a later, unified system, not eight independent bots.
- No live DNS, payments, production database changes or destructive operations without approval.
- Stage 2 proceeds only after Stage 1 review/approval.

**Open decisions:**

1. Mission/motto final wording.
2. Working scope of DoSpace, Do Web and DoHost.
3. Infrastructure hostnames and authentication hostname.
4. Database/hosting direction and recovery objectives.
5. Homepage technology stack and deployment/preview approach.
6. Content for announcements/contact/footer and logo asset.
7. Stage 5 service order.
8. DoBot member/staff-facing scope and Stage 2 homepage treatment.

---

## 11. Current status and next step

Stage 1 documentation has been prepared for review. No application code, database, DNS, deployment, payment or production change has been made.

The next step is review and approval of the blueprint, decisions and roadmap. If approved, the next stage is Stage 2: build and test the official homepage, keeping DoBot and remaining services at documentation/integration-point stage.
