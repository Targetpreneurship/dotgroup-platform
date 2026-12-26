# DOTGROUP Domain and Service Map

**Status:** Planned architecture. No live DNS, TLS, routing or deployment has been configured.

**Main domain:** `dotgroup.top`  
**Rule:** Every DOTGROUP service operates under `dotgroup.top` using its own subdomain. Unrelated root domains are not used for DOTGROUP services.

---

## 1. Domain strategy

`dotgroup.top` is the official main domain and hosts the official homepage. Customer-facing services use dedicated subdomains. Infrastructure services use separate, clearly labelled hostnames so that administrative, API, status and documentation traffic is not confused with public brands.

The domain model supports:

- One main website at the apex.
- One subdomain per planned customer-facing service.
- Separate infrastructure hostnames for authentication, APIs, administration, status and documentation.
- HTTPS for public services.
- Consistent redirects and aliases where required, subject to approval.
- Clear ownership and change control for DNS and domain-related configuration.

The following are planned addresses, not live records. No DNS zone, certificate, load balancer, deployment or production cut-over has been created.

---

## 2. Customer-facing service map

Working purposes are proposed where a service name alone does not define its scope. They are intended to guide Stage 1 review and should be confirmed during the relevant build stage. They do not replace later product definition.

| Service | Planned hostname | Working purpose | Primary users | Identity and data relationship | Planned stage |
|---|---|---|---|---|---|
| Main website | `dotgroup.top` | Official DOTGROUP homepage: branding, mission, about, services, DoSpace/Do Web/DOTGROUP TV introductions, announcements, contact, footer and login/registration entry points. | Public visitors, prospective members, members | Public content; login/registration entry points point to the central identity experience, not a separate registration system. | Stage 2 |
| DoBot | `dobot.dotgroup.top` | One unified AI system with specialised assistants for guidance, earning, business, creator, learning, support, wallet and developer needs. | Members, creators, developers and authorised staff | Central member identity and entitlements; future memory and operational data in an isolated DoBot schema. Full build is Stage 6; integration points are documented now. | Stage 6 |
| DoSpace | `dospace.dotgroup.top` | Working scope: a member’s personal workspace and digital home, including shared profile, preferences, saved content and service-facing dashboard. Final scope to be confirmed in Stage 3. | Members | Central identity plus a `dospace` schema owned by DoSpace. | Stage 3 |
| Do Web | `doweb.dotgroup.top` | Working scope: a web creation and web management platform for building, publishing and managing web experiences. Final scope to be confirmed in Stage 4. | Members, creators, businesses | Central identity plus a `doweb` schema owned by Do Web. | Stage 4 |
| DoChat | `dochat.dotgroup.top` | Messaging and chat between members and supported contexts. | Members | Central identity plus a `dochat` schema owned by DoChat. Media may use object storage with metadata in the service schema. | Stage 5 |
| DoCommunity | `docommunity.dotgroup.top` | Communities, groups, discussion and member participation. | Members | Central identity plus a `docommunity` schema owned by DoCommunity. | Stage 5 |
| DoLearn | `dolearn.dotgroup.top` | Learning: courses, learning paths, lessons, progress and assessments. | Learners, educators, members | Central identity plus a `dolearn` schema owned by DoLearn. | Stage 5 |
| DOTGROUP TV | `tv.dotgroup.top` | Video streaming and curated/original content. | Public and members, depending on content | Central identity for member accounts where required; media assets and playback metadata stored outside the relational core where appropriate. | Stage 5 |
| DOCART | `docart.dotgroup.top` | Art and creative marketplace: artists, works, discovery and transactions where enabled. | Artists, collectors, members | Central identity plus a `docart` schema owned by DOCART. Payments are out of scope until explicitly approved. | Stage 5 |
| DoHost | `dohost.dotgroup.top` | Working scope: hosting and infrastructure services for members and businesses. Final scope to be confirmed in Stage 5. | Members, businesses | Central identity plus a `dohost` schema owned by DoHost. Billing and payments are out of scope until explicitly approved. | Stage 5 |

### Service design notes

- **DoSpace** is the first member-facing service after the homepage and is intended to demonstrate the central identity and database foundation.
- **Do Web** follows DoSpace only after DoSpace has been completed, tested and approved.
- **DoChat, DoCommunity, DoLearn, DOTGROUP TV, DOCART and DoHost** are Stage 5 services. Their detailed scopes, dependencies and build order will be confirmed in the roadmap and product definitions.
- **DoBot** remains a Stage 6 build. Its homepage presence in Stage 2 should explain the future AI system without pretending that the assistant is already operational.
- **Payments and billing** are not part of Stage 1. If a service later requires payments, a separate approved design, security review and integration plan is required.
- **Media and files** should use appropriate object storage or media services where databases are not suitable. Database records should contain metadata and safe references, not large binary payloads.

---

## 3. Proposed infrastructure hostnames

These are proposed platform hostnames, not additional public brands. They should be treated as internal or operational surfaces until their exposure model is approved.

| Proposed hostname | Proposed purpose | Access model |
|---|---|---|
| `auth.dotgroup.top` | Central authentication and identity entry experience. | Members and staff; secure sessions; MFA for privileged access. |
| `api.dotgroup.top` | Central API or integration layer for services and approved clients. | Authenticated and authorised; rate limits; service-to-service credentials where needed. |
| `platform.dotgroup.top` | Administrative and back-office console. | Staff and administrators only; MFA, least privilege, audit and approval workflows. |
| `status.dotgroup.top` | Service status and incident communications. | Public read-only, with authenticated incident management if required. |
| `docs.dotgroup.top` | Product, platform and developer documentation. | Public where appropriate; restricted material only where required. |

If the central authentication experience is instead embedded within another approved hostname, the final hostname map should be updated before Stage 2. The important rule is that there remains one central authentication and authorisation path, not several parallel login systems.

---

## 4. Hostname inventory

### Customer-facing

- `dotgroup.top` — main website
- `dobot.dotgroup.top` — DoBot
- `dospace.dotgroup.top` — DoSpace
- `doweb.dotgroup.top` — Do Web
- `dochat.dotgroup.top` — DoChat
- `docommunity.dotgroup.top` — DoCommunity
- `dolearn.dotgroup.top` — DoLearn
- `tv.dotgroup.top` — DOTGROUP TV
- `docart.dotgroup.top` — DOCART
- `dohost.dotgroup.top` — DoHost

### Proposed infrastructure

- `auth.dotgroup.top` — central authentication/identity
- `api.dotgroup.top` — central API/integration
- `platform.dotgroup.top` — administrative console
- `status.dotgroup.top` — status and incidents
- `docs.dotgroup.top` — documentation

### Naming rules

- Use lowercase, simple and readable names.
- Do not create a customer-facing service on an unrelated root domain.
- Do not create a separate public brand for a subdomain that is actually infrastructure.
- Use one primary hostname per service. Avoid unnecessary deep subdomains for public services.
- Environment and staging names must be approved and protected; they should not expose production data or unauthenticated administrative interfaces.
- If a `www` alias is used, it should consistently redirect to the official apex or the chosen canonical host, subject to approval.

---

## 5. DNS, TLS and deployment governance

The following are planned controls, not current actions:

1. **Approval before change.** DNS records, nameserver changes, certificate issuance, routing and deployments require explicit approval.
2. **One source of truth.** DNS and deployment configuration should be documented and, where possible, managed as code or through a controlled platform.
3. **HTTPS by default.** Public services should use TLS, strong certificate configuration and appropriate security headers.
4. **Canonical host.** Decide and document the canonical host for the apex and any aliases.
5. **Redirects.** Redirects must be intentional, tested and documented. Avoid redirect chains and unintended exposure of internal hosts.
6. **Environment separation.** Production, staging and development environments must be separated. Non-production environments should not be publicly reachable without protection.
7. **Certificate and domain monitoring.** Monitor certificate expiry, DNS health, domain expiry and service availability.
8. **Ownership.** Assign clear ownership for domain registration, renewal, DNS, certificates and incident response. Registration and renewal ownership should be confirmed.
9. **No secrets in DNS or repository records.** DNS provider credentials, API tokens and private keys must be managed securely and never committed.
10. **Rollback.** Every DNS or deployment change should have a documented rollback or mitigation path.

---

## 6. Domain and service order

The approved development sequence remains:

1. **Stage 1:** Master blueprint and technical documentation.
2. **Stage 2:** Official homepage at `dotgroup.top`.
3. **Stage 3:** DoSpace at `dospace.dotgroup.top`, using the central identity and database foundation.
4. **Stage 4:** Do Web at `doweb.dotgroup.top`, on the same foundation.
5. **Stage 5:** Remaining services according to the roadmap and confirmed product definitions.
6. **Stage 6:** Full DoBot development using the documented architecture.

DoBot, DoChat, DoCommunity, DoLearn, DOTGROUP TV, DOCART and DoHost must not be built before their preceding approval gates are met, unless the user explicitly changes the sequence.

---

## 7. Domain-related open decisions

- Confirm the final working scope of DoSpace, Do Web and DoHost.
- Confirm whether `auth.dotgroup.top` is the preferred central authentication hostname.
- Confirm whether infrastructure hostnames should be publicly resolvable or internal only.
- Confirm domain registration, renewal and DNS ownership.
- Confirm whether any `www` alias or redirect is required.
- Confirm the original DOTGROUP logo and any brand guidelines before final homepage branding.
- Approve the DNS and deployment approach before any live configuration.
