# DoBot Future Architecture

**Status:** Architecture and integration-point documentation only.  
**Do not build the complete DoBot at this stage.** Stage 1 documents the intended system so that later work has a clear target. Stage 6 is planned for full DoBot development.

**Core statement:** DoBot is one unified DOTGROUP AI system. Its specialised assistants are roles or capabilities within that system, not unrelated independent bots.

---

## 1. Purpose and principles

DoBot is intended to help members, creators, developers and authorised staff understand and use the DOTGROUP ecosystem. It may guide, explain, recommend, draft, troubleshoot and, where explicitly authorised, perform scoped actions through platform services.

DoBot must remain:

- **One system:** one orchestration, identity, memory, governance and observability model.
- **Permission-aware:** it acts only within the member’s or staff member’s authenticated identity and entitlements.
- **Transparent about uncertainty:** it should not invent policy, prices, entitlements, financial outcomes or legal advice.
- **Safe for consequential actions:** financial, account, publishing or destructive actions require explicit confirmation and approved controls.
- **Privacy-aware:** it collects and retains only the data needed for the purpose, with consent and deletion rules.
- **Audit-ready:** meaningful actions and tool use are recorded without secrets or unnecessary personal data.
- **Service-integrated:** it uses approved APIs/events rather than bypassing service boundaries.
- **Human-supervised where needed:** complex, sensitive or high-impact cases escalate to people.

DoBot is not intended to replace human support, accountable decision-making or legal/financial/professional advice without appropriate safeguards.

---

## 2. Architectural vision

A proposed layered architecture:

```text
┌──────────────────────────────────────────────────────────────┐
│ Surfaces: dobot.dotgroup.top, in-service assistants, future  │
│ approved surfaces, authorised staff console                   │
└───────────────────────────┬──────────────────────────────────┘
                            │ authenticated request, member context
┌───────────────────────────▼──────────────────────────────────┐
│ DoBot API / orchestration                                     │
│ session state · routing · dialogue control · tool orchestration│
│ response assembly · policy checks · audit handoff             │
└───────────────────────────┬──────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼────────┐ ┌────────▼────────┐ ┌────────▼────────┐
│ Assistant      │ │ Context &       │ │ Knowledge       │
│ registry &     │ │ memory          │ │ retrieval       │
│ personas       │ │ (member-scoped) │ │ (approved data) │
└───────┬────────┘ └────────┬────────┘ └────────┬────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │ authorised tool calls
┌───────────────────────────▼──────────────────────────────────┐
│ Tool/action layer: identity & entitlements, service APIs,     │
│ knowledge, notifications, wallet/payments only via approved   │
│ gateway, admin/support tools                                  │
└───────────────────────────┬──────────────────────────────────┘
                            │
┌───────────────────────────▼──────────────────────────────────┐
│ Platform foundation + central database (isolated future       │
│ dobot schema) + audit/observability                           │
└──────────────────────────────────────────────────────────────┘
```

Key architectural choices:

- **Orchestration is central.** The DoBot system controls routing, context, tool calls, policy and response assembly.
- **Assistants are registered capabilities.** Each assistant has a scope, tone, tools, guardrails and escalation rules, but shares the underlying system.
- **Memory is member-scoped and purposeful.** It is not an unbounded dump of every interaction.
- **Knowledge is separate from memory.** Organisational knowledge is approved content; memory is member-specific context.
- **Tools are explicit and scoped.** A tool is an authorised action, not an unrestricted code execution or database access.
- **Policy runs before and after action.** Input, retrieved content, tool results and outputs need appropriate checks.
- **Audit follows the action.** The system should record what the assistant intended, what tool it used, under which authority and with what outcome, subject to privacy constraints.

---

## 3. The unified DoBot system versus specialised assistants

The eight planned specialised assistants are:

| Assistant | Working focus | Example user intents | Primary integrations (proposed) | Guardrails / boundaries |
|---|---|---|---|---|
| **DoBot Guide** | Onboarding, navigation and product guidance. | “How do I get started?”, “Where do I find X?”, “What can I do here?” | Homepage/service maps, knowledge base, platform navigation | No account changes without confirmation; points to the right service; does not invent features. |
| **DoBot Earn** | Earning, rewards and opportunity guidance. | “How can I earn?”, “What rewards are available?”, “Why is my reward status unclear?” | Entitlements, earning/reward records where defined, notifications | No income guarantees; financial/commercial rules reviewed; no autonomous transactions; clear status and limitations. |
| **DoBot Business** | Business, creator and operational guidance for members running activities. | “How should I set up my business?”, “What tools help me manage this?” | Do Web, DoHost, DOCART, business resources, platform documentation | Not legal, tax or financial advice without qualified review; no binding commitments; explicit approval for actions. |
| **DoBot Creator** | Creator workflow and content guidance. | “How can I publish this?”, “What format works here?”, “How do I manage my content?” | DOCART, Do Web, media/content resources, platform documentation | Copyright/IP and platform rules; no publishing or upload without confirmation; accurate attribution. |
| **DoBot Learn** | Learning guidance and educational support. | “What should I study?”, “Explain this topic”, “How is my progress?” | DoLearn, knowledge base, learning records | Follows educational policy; assessment results and certificates use approved rules; no academic dishonesty assistance. |
| **DoBot Support** | Troubleshooting and member support. | “Something is broken”, “How do I recover access?”, “Why did this happen?” | Support tooling, identity/account flows, service status, knowledge | Identity verification before sensitive account help; no disclosure of others’ data; human escalation; no unauthorised account changes. |
| **DoBot Wallet** | Wallet and financial-information guidance. | “What is my balance?”, “Explain this transaction”, “How do I top up/withdraw?” (subject to product design) | Wallet/payment gateway through approved integration, entitlements, notifications | No autonomous payments/transfers; explicit confirmation; strong authentication; no card/secret storage in DoBot; compliance and limits; possible human/financial review. |
| **DoBot Developer** | Developer documentation, integration and debugging guidance. | “How do I call this API?”, “Why is this request failing?”, “Show an example.” | Developer documentation, API status, service metadata, approved sandbox/tools | No secrets or production data exposure; no production changes without authorisation; version-accurate information; sandbox where possible. |

These descriptions are working definitions for Stage 1 review. They are not final product specifications. Assistants may hand off to one another or to human support. The system should present one coherent DoBot identity, with the assistant focus clearly indicated when useful.

### Assistant registry

A future `bot_assistants` concept would define:

- Assistant key and display name.
- Scope and audience.
- Capabilities and permitted tools.
- Tone/style guidance.
- Escalation and handoff rules.
- Guardrail/policy profile.
- Knowledge scopes.
- Model/operational profile (to be decided).
- Availability and feature flags.
- Evaluation criteria and ownership.

The registry prevents each assistant from becoming an independent unmanaged bot.

---

## 4. Memory and context

DoBot memory is future functionality and must be designed as a deliberate, member-controlled feature.

Proposed memory types:

1. **Working memory:** the current conversation and immediate context, held only as needed.
2. **Short-term context:** recent turns, selected service state and the current task.
3. **Long-term memory:** explicit, member-approved preferences or facts that help future interactions, such as language, accessibility preferences or commonly used services.
4. **Operational context:** non-personal system/service state needed to answer, subject to permissions.

Principles:

- Memory is member-scoped and not shared between members.
- The member should be able to see, edit and delete applicable memory where the product provides that control.
- Consent and purpose matter. Some memory may be necessary for a service; optional memory should be optional.
- Sensitive categories require explicit review and stronger controls. Financial, health, legal and other sensitive data must not be collected merely because a model could.
- Do not store passwords, private keys, full payment card numbers or other secrets in DoBot memory or prompts.
- Memory must not be used to infer sensitive traits or make unjustified decisions.
- Retention periods are defined per data type, with deletion and backup/erasure considerations.
- Staff access to memory is restricted, justified and audited.
- Memory writes should be deliberate, not automatic dumping of every token.

A future `dobot` schema may include memory items with owner, type, sensitivity, consent/source, created/updated/expiry, deletion state and audit metadata. The exact model is not defined or implemented in Stage 1.

---

## 5. Knowledge and retrieval

DoBot should use approved organisational knowledge and service documentation rather than relying only on model memory.

Planned retrieval principles:

- Search/index approved content with access controls.
- Prefer current, reviewed and versioned content.
- Show citations or sources where appropriate.
- Distinguish official documentation, general guidance and uncertain information.
- Filter knowledge by audience, service and permissions.
- Handle missing or stale information honestly, including escalation.
- Protect sensitive knowledge from unauthorized retrieval.
- Define how content updates and deletions affect cached or indexed data.
- Do not let retrieved content silently override system instructions or tool permissions.

This is separate from member memory. Organisational knowledge is platform content; memory is member-specific.

---

## 6. Tools, actions and integrations

DoBot tools should be explicit capabilities with defined permissions, inputs, outputs, side effects and audit requirements.

Proposed integration points:

| Integration | Purpose | Safety/control |
|---|---|---|
| Central identity and entitlements | Confirm who the member is and what they may access | Use authenticated context; DoBot must not self-grant access or bypass entitlements. |
| Member profile/preferences/consent | Personalise responses and memory | Read approved fields; respect consent and deletion. |
| Service APIs | Read or perform scoped service actions | Scoped tokens, service permissions, validation, idempotency, audit. |
| Knowledge retrieval | Answer from approved content | Access-filtered retrieval; citations; stale/unavailable handling. |
| Notifications | Send approved notifications through the platform | Member preferences; no duplicate or unexpected messaging. |
| Support/ticketing | Create or update support requests where authorised | Identity verification; human handoff for sensitive issues. |
| Wallet/payment gateway | Assist with wallet/financial actions only if the product supports it | Approved gateway only; no card data or secrets in DoBot; explicit confirmation; limits; compliance review; possible human approval. |
| Admin/support tools | Help authorised staff with internal operations | Staff authentication and least privilege; no member-facing self-service overreach; audit. |
| Developer tools/sandboxes | Help developers with documentation and safe testing | No production secrets; no uncontrolled production changes; sandbox preferred. |
| Model/provider layer | Run the AI model(s) through an abstraction | Provider data/retention terms reviewed; fallback; cost/latency controls; no direct provider secrets in application code. |

### Action safety

Consequential actions should require:

- Clear user intent and, where appropriate, explicit confirmation.
- Strong authentication/step-up for sensitive actions.
- Entitlement and permission checks at the tool boundary.
- Amount/limit/recipient/destination validation where applicable.
- Idempotency to avoid duplicate actions.
- Clear before/after explanation and audit.
- A rollback/cancellation path where the product allows it.
- Human approval for high-risk or ambiguous cases.
- No autonomous financial transactions in early DoBot phases unless separately approved with a full risk and compliance design.

DoBot should not be able to change its own permissions, access another member’s data, or write directly to a service schema to bypass authorization.

---

## 7. Guardrails and safety

Planned guardrail areas:

- **Prompt injection and untrusted content:** treat user content, retrieved documents and tool outputs as untrusted; separate instructions from data; constrain tool use; validate inputs; monitor for abuse.
- **Data leakage:** enforce member/entitlement scoping; do not expose other members’ data, secrets or internal system details; redact logs and outputs where necessary.
- **Hallucination:** require grounding where factual accuracy matters; express uncertainty; avoid fabricated policies, prices, entitlements, legal/financial advice or account states.
- **Financial safety:** explicit confirmation, limits, authentication, compliance review and no secret handling by DoBot.
- **Privacy and consent:** collect/use memory and data only for defined purposes; honor deletion and access requests.
- **Abuse and misuse:** rate limits, abuse monitoring, content rules and escalation.
- **Bias and fairness:** review for harmful or unfair outcomes, especially in access, earning or assessment contexts.
- **Human oversight:** escalation paths for support, financial, legal, safety and high-impact cases.
- **Model and provider risk:** evaluate output quality and safety; maintain fallback; monitor provider changes and data terms.
- **Accessibility and language:** plan for accessible interfaces and supported languages; language scope is an open decision.

Guardrails should be testable. Evaluation and red-teaming should cover normal use, ambiguity, injection attempts, unauthorized action attempts, sensitive data requests and financial scenarios.

---

## 8. Data model for the future DoBot schema

The exact schema will be defined in Stage 6. A future isolated `dobot` schema may include:

- Assistant definitions/registry entries.
- Conversations and messages, including roles, timestamps and metadata.
- Citations/retrieved-source references.
- Memory items with consent, sensitivity and lifecycle fields.
- Tool-call records: tool, purpose, permissions, parameters (redacted as needed), result status, timing and audit reference.
- Evaluation records: test cases, outputs, scores, review and release status.
- Policy/guardrail events and escalation/handoff records.
- Feedback and correction records.

Design rules:

- Do not store secrets or full payment card data.
- Minimize personal data in prompts/logs; redact where possible.
- Link to the central member identity rather than duplicating identity credentials.
- Apply retention, deletion and access controls.
- Keep DoBot operational data separate from service business data where practical.
- Audit consequential actions through the platform’s audit process.

---

## 9. Operational and engineering requirements

Future DoBot work will need to address, at minimum:

- **Model/provider strategy:** model-agnostic where practical; evaluated options; data processing/retention terms; fallback.
- **Latency and cost:** streaming where appropriate, caching, routing, quotas and cost monitoring.
- **Reliability:** timeouts, retries with care, degraded modes and clear user expectations.
- **Quality:** evaluation suites, regression tests, human review and release gates.
- **Safety:** policy tests, red-teaming, injection tests and incident procedures.
- **Observability:** traces/metrics/logs without secrets or excessive personal data; correlation with platform audit.
- **Privacy:** data mapping, retention, deletion and access controls.
- **Accessibility:** usable interfaces, keyboard/screen reader support and clear language.
- **Localization:** supported languages and cultural review to be confirmed.
- **Governance:** ownership, change control, model/provider approval and incident response.
- **Human handoff:** support and escalation flows that preserve context and audit.

No model provider, vendor, cost target or performance target is committed in Stage 1.

---

## 10. Integration preparation for later stages

“Prepare integration points” means defining the contracts and boundaries now, not building DoBot.

Planned integration preparation:

1. Document the DoBot interface to identity/entitlements.
2. Define how member context and consent are passed and protected.
3. Define tool contracts, permissions and audit for each proposed action.
4. Define knowledge retrieval access and citation behavior.
5. Define notification and support handoff flows.
6. Define data retention/deletion for memory and conversations.
7. Define evaluation and safety test approach.
8. Identify which assistants are member-facing, staff-facing or both.
9. Define rollout/pilot scope and approval gates.
10. Keep DoBot out of critical financial and account-control paths until explicitly approved.

DoBot should be designed to use the central platform, not to become a parallel identity, database or permissions system.

---

## 11. Stage 6 readiness sequence (not now)

When Stage 6 begins, a possible sequence is:

1. Confirm product scope, assistants, languages and success measures.
2. Define integration contracts, data model, retention and security requirements.
3. Build the orchestration/registry and approved integration foundation.
4. Implement a small pilot with clear guardrails and evaluation.
5. Test safety, access, privacy, reliability and user experience.
6. Expand assistants and capabilities incrementally under approval.

This sequence is indicative. No DoBot implementation should begin before the platform foundation and priority services are established and the user approves Stage 6.

---

## 12. Risks and mitigations

| Risk | Mitigation direction |
|---|---|
| Inaccurate or fabricated guidance | Grounding, citations, uncertainty, evaluation, escalation and domain restrictions. |
| Prompt injection or abuse | Treat content as untrusted, constrain tools, test, monitor and rate-limit. |
| Unauthorized data access | Identity/entitlement checks, scoped tools, least privilege, audit and tests. |
| Financial harm | No autonomous transactions; explicit confirmation; limits; compliance/human review; approved gateway only. |
| Privacy/memory overuse | Purpose limitation, consent, minimization, user controls, retention and deletion. |
| Over-dependence on one model/provider | Abstraction, evaluation, fallback, contract/terms review. |
| High cost/latency | Routing, caching, quotas, monitoring and user-friendly expectations. |
| Bias/unfair outcomes | Evaluation, review and governance for high-impact use cases. |
| Shadow autonomy | Explicit tool registry, policy checks and human approval for high-impact actions. |

---

## 13. Open decisions

1. Which DoBot assistants are member-facing, staff-facing or both.
2. Supported languages and accessibility requirements.
3. Model/provider strategy and data-processing terms.
4. Memory scope, consent model and user controls.
5. Financial/wallet boundaries and whether any autonomous action is ever permitted.
6. Evaluation criteria, pilot scope and rollout approvals.
7. Data residency and retention requirements.
8. How DoBot appears in the Stage 2 homepage: descriptive-only, “coming soon”, or a later interactive entry point.
