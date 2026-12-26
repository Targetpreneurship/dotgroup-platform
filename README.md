# dotgroup-platform

Official repository for the **DOTGROUP** digital ecosystem.

DOTGROUP is planned as one connected ecosystem: one central platform, one shared member identity, one shared database foundation, one unified DoBot AI system and many connected services operating under `dotgroup.top`.

> **Current stage:** Stage 1 — Master Blueprint and technical documentation.  
> **Status:** Documentation prepared for review. No application code, database migration, DNS record, deployment, payment or production change has been made.

**Guiding principle:** ONE DOTGROUP. ONE CENTRAL PLATFORM. ONE SHARED DATABASE FOUNDATION. ONE UNIFIED DOBOT. MANY CONNECTED SERVICES.

---

## Documentation

| Document | Purpose |
|---|---|
| [DOTGROUP Master Blueprint](docs/DOTGROUP-MASTER-BLUEPRINT.md) | Master architecture, identity/organisation, domains, database, authentication, administration, DoBot, integration, security and roadmap summary. |
| [Domain and Service Map](docs/DOMAIN-AND-SERVICE-MAP.md) | Planned service and infrastructure hostnames, working scopes, naming rules and DNS/deployment governance. |
| [Central Database Design](docs/CENTRAL-DATABASE-DESIGN.md) | Central database foundation, schemas, core identity/platform data, data boundaries, Row Level Security, events, backups and growth path. |
| [Geographical Location System](docs/GEOGRAPHICAL-LOCATION-SYSTEM.md) | Worldwide cascading geographical location system for registration and all services: countries, administrative divisions, places, data sources, verification, import process and testing. |
| [DoBot Future Architecture](docs/DOBOT-FUTURE-ARCHITECTURE.md) | One unified DoBot system, its eight specialised assistants, memory, knowledge, tools, guardrails, future data model and integration points. |
| [Security and Data Protection](docs/SECURITY-AND-DATA-PROTECTION.md) | Authentication, authorization, data protection, administrative security, audit, resilience, incident response and assurance. |
| [Platform and Service Integration](docs/PLATFORM-AND-SERVICE-INTEGRATION.md) | Platform layers, API/event patterns, data ownership, integration flows, contracts and operations. |
| [Development Roadmap](docs/DEVELOPMENT-ROADMAP.md) | Stages 1–6, deliverables, exit criteria, approval gates, testing, risks and current status. |

---

## Planned services

All services use `dotgroup.top` and a planned subdomain:

- Main website: `dotgroup.top`
- DoBot: `dobot.dotgroup.top`
- DoSpace: `dospace.dotgroup.top`
- Do Web: `doweb.dotgroup.top`
- DoChat: `dochat.dotgroup.top`
- DoCommunity: `docommunity.dotgroup.top`
- DoLearn: `dolearn.dotgroup.top`
- DOTGROUP TV: `tv.dotgroup.top`
- DOCART: `docart.dotgroup.top`
- DoHost: `dohost.dotgroup.top`

These are planned addresses. No live DNS or deployment has been configured.

---

## Development sequence

1. **Stage 1:** Master blueprint and technical documentation — current stage.
2. **Stage 2:** Official homepage at `dotgroup.top`.
3. **Stage 3:** DoSpace at `dospace.dotgroup.top`, with the central identity/database foundation baseline.
4. **Stage 4:** Do Web at `doweb.dotgroup.top`, on the same foundation.
5. **Stage 5:** Remaining services according to the roadmap.
6. **Stage 6:** Full DoBot development using the documented architecture.

Each stage must be built, tested, fixed, verified, committed/pushed where required, and approved before the next stage. Live DNS, production databases, live payments and destructive operations require separate explicit approval.

DoBot is documented now but must not be built completely at this stage.

---

## Repository status

- This repository currently contains Stage 1 documentation only.
- No application code, database migrations, DNS configuration or deployments have been added.
- The original DOTGROUP logo asset has not been supplied. A placeholder location and branding note are in [`brand/README.md`](brand/README.md); final homepage branding requires the original asset.
- Login/registration entry points on the future homepage must use the central identity experience, not a separate service registration system.

---

## Security and data protection

Security is part of every stage. The project is designed around central authentication, least privilege, scoped authorization, audit, secret management, encryption in transit/at rest where supported, backups/restore testing, input validation and privacy/retention controls. No system is claimed to be completely hack-proof.

Private keys, passwords, tokens and sensitive member information must never be exposed in repositories, chat, logs or documentation.

---

## Next step

Review the Stage 1 documentation and approve or revise the open decisions. If approved, Stage 2 is the official homepage build and test at `dotgroup.top`.
