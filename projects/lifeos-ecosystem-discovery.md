# LifeOS / Personal Software Ecosystem — Discovery Record

> **Status:** This is a **discovery record, not an implementation specification.** It captures a product discovery discussion: confirmed decisions, explicit interaction choices, open questions, and non-goals. It is intentionally not a build spec — several items below remain deliberately undecided and must not be treated as implied requirements.

---

## Decision summary (brief)

- **LifeOS is the connective tissue / orchestration hub** of a personal software ecosystem — **not** one giant dashboard or a monolithic app. Specialized applications are independent.
- **Confirmed LifeOS responsibilities:** conversational personality; universal natural-language capture; persistent contextual memory; intent/entity resolution; orchestration; notifications; explainability; cross-app search/context; shared intelligence exposed by API.
- **Dashboard** = minimal practical daily command center, not an everything dashboard. Quick Capture always available.
- **Proactive help** is mostly event-driven practical nudges; suggestions are unobtrusive, explain relevance, and never become commitments automatically.
- **Ecosystem apps** keep their own UI, domain logic, data ownership, and independent deployment/release cycles; they keep working if LifeOS is offline/unavailable.
- **AI:** multiple swappable local/cloud/specialist models; local/free-first; minimize/redact external data; approval before sending sensitive data; local records are source of truth.
- **Infrastructure:** free-first, local-first, user-owned/self-hosted; Windows laptop as likely host; offline-capable; standard-format export; no vendor lock-in.
- **Two separate GitHub repositories:** application source repo and local installer/setup repo, separately versioned.
- Many details remain **undecided** (see Open decisions register).

### Confirmed vs open (at a glance)

| Area | Confirmed | Still open |
|------|-----------|------------|
| Architecture | Ecosystem of independent apps; LifeOS as orchestration hub; shared intelligence APIs | Shared memory API contract; entity identity model; app registry/discovery; auth between apps |
| Dashboard | Minimal command center; Quick Capture always available | Exact widgets/layout |
| Notifications | Push/dashboard alerts, daily debrief, weekend digest, priority tiers | Schedule, quiet hours, urgency rules |
| Memory | Capture casual mentions; classify facts/preferences/etc.; ask when stale; no telemetry profiling | Inspection/edit/merge/delete UI |
| AI | Swappable local/cloud/specialist; local-first; redact/require approval | Model routing |
| Infra | Local-first, self-hosted, Windows host, offline-capable, export, no lock-in | Host specs/deployment; remote access solution |
| Data | Standard formats export; no spreadsheets as system DB | Sync conflict resolution; data contracts/converters; API version compatibility |

---

## 1. Vision

This is a **personal software ecosystem**, not one giant dashboard or monolithic app.

- **LifeOS is the connective tissue / orchestration hub.**
- **Specialized applications are independent.**

LifeOS connects and orchestrates; it does not try to absorb every domain into itself.

## 2. Confirmed LifeOS responsibilities

LifeOS owns and is responsible for:

1. **Conversational personality** — the natural-language, personable interface layer.
2. **Universal natural-language capture** — capture anything the user says/types in natural language.
3. **Persistent contextual memory** — remember context across sessions.
4. **Intent/entity resolution** — understand what the user means and resolve the entities involved.
5. **Orchestration** — coordinate actions across the ecosystem.
6. **Notifications** — surface timely, relevant nudges and alerts.
7. **Explainability** — explain why it did or suggested something.
8. **Cross-app search/context** — search and provide context across connected information.
9. **Shared intelligence exposed by API** — expose memory/context/intelligence to other apps via API.

## 3. Explicit interaction decisions

These are the agreed-upon interaction behaviors:

- **Autonomous low-risk actions** are allowed, with a **clear report of what changed**.
- **Confirmation is required for consequential or ambiguous actions.**
- **Ask for clarification when ambiguity could cause meaningful mistakes.**
- **Prefer reversible actions / undo where possible.**
- **Casual mentions can be remembered.**
- **Memory classifies** information into: facts / preferences / interests / intentions / commitments / temporary context.
- **Sensitive info may be remembered locally** and only used when relevant.
- **When information may be stale, ASK if it is still true** rather than silently expiring or overwriting it.
- **Do not infer user preferences from behavioral telemetry or silently profile behavior.**
- **Capture mood/health context only when the user mentions it** — no prompted daily check-ins.
- **Maintain a running list of research interests/questions**, but **do not proactively research them.**
- **Distinguish task vs want vs thought** as distinct categories.

## 4. Dashboard

The dashboard is a **minimal, practical daily command center**, not an everything dashboard.

- **Quick Capture is always available** (text/voice, via widget / Siri / phone as feasible).
- **Useful default display includes:**
  - Today's calendar / appointments
  - Daily food plan
  - Reminders needing attention
  - Optional weather
  - Concise daily briefing
- **Do NOT show** research interests, recent conversations, or active projects **unless asked.**
- **Daily food plan is desired.** Inventory / available ingredients are **optional and may be stale — never a hard constraint.**

## 5. Proactive help

Proactive help is **mostly event-driven practical nudges**, for example:

- Birthday → consider gifts
- Anniversary → planning
- Upcoming trip → essentials
- Renewal / deadline → flag

Principles:

- Suggestions are **unobtrusive** and **explain their relevance**.
- Suggestions **never become commitments automatically.**
- **Shopping / purchasing is not necessarily a core feature.**

## 6. Notifications

- Delivery includes **push / dashboard alerts, a daily debrief, and a weekend digest**, with **priority tiers**.
- **Do not infer disinterest or retire notifications just because the user reads/clears them without opening.**

## 7. Timeline, reminders and search

- **Timeline:** chronological record of **significant life events**.
- **Reminders:** distinguish **one-time vs recurring** reminders, **deadlines, follow-ups, waiting-on, and preparation** as distinct types.
- **Search:** **natural-language search across connected information**; **cite/retrieve the original source** and **distinguish facts from guesses.**

## 8. External integrations

- Integrate **calendar / contacts / email / GitHub / Brain Dump / other services** as useful, but **no exhaustive integration catalog now.**
- Build a **stable connector/API contract**; **add connectors and converters later when needs arise.**
- **Per-service granular permissions.**
- **Data source of truth can vary** per integration.
- **Bidirectional sync is acceptable** where appropriate.
- **User-provided instruction is authoritative.**
- **Conflict handling remains an open design item.**

## 9. Ecosystem architecture

- **LifeOS does not own specialized domain data/logic.**
  - *Example:* the nutrition app owns recipes, meal plans, and nutrition calculations; LifeOS can request meal recommendations and display today's plan.
- **Separate apps have:**
  - Their own UI
  - Their own domain logic
  - Their own data ownership
  - Independent deployment / operation / release cycles
  - They **keep working if LifeOS is offline/unavailable.**
- **Shared intelligence / memory / context APIs** can be used by apps **without duplicating entire databases.**
- Use **standard API contracts and shared entity identifiers / data standards.**
- **Connector architecture can grow;** third-party apps may be integrated later **without pre-enumerating them.**
- **Avoid premature microservices / distributed complexity.**

## 10. AI

- **Multiple swappable local / cloud / specialist models.**
- **Local / free-first;** use cloud **only where useful.**
- **Minimize / redact external data** and **require approval before sending**, especially sensitive data.
- **Local records are the source of truth.**

## 11. Infrastructure

- **Free-first, local-first, user-owned / self-hosted.**
- **Windows laptop is the likely host;** other devices access it **over the home network.**
- **Secure remote access while away** without exposing the server publicly.
- Support **offline capture / search / dashboard** and **queue / retry external actions.**
- **Lightweight automatic local backups with restore.**
- **Export all data in standard formats** (JSON / CSV / Markdown / attachments).
- **No mandatory subscriptions, proprietary platform dependency, or vendor lock-in.**

## 12. Separate repos / packages requirement

The **application source repo** and the **local installer/setup repo** are **distinct GitHub repositories.**

- **Application repo** contains: app source / API / schemas / migrations / logic / tests / docs, and supports normal Git version control.
- **Local setup repo** contains: a downloadable simple-click installer/setup, scripts / Docker Compose / config templates / database init / dependency setup / backup-restore / update / uninstall. It **installs versioned app releases** and **does not duplicate source.**
- Keep them **separately versioned.**
- A **local wake-word assistant is not required.**

## 13. Free spreadsheet preference

- **Use free tools wherever practical.**
- **LibreOffice Calc is the preferred free local Excel alternative.**
- Maintain **XLSX / CSV compatibility.**
- **Do not require paid Excel.**
- **Spreadsheets are not the system database.**

## 14. Existing ecosystem / project follow-up

- **Create a tracked action item** to review existing projects and **update their integration approach to use TinyFish where appropriate**, rather than treating TinyFish as a one-off.
  - **Assess per project;** preserve each project's independence.
  - **Use TinyFish for web/browser automation and relevant web workflows.**
  - **Do not force it into projects where it does not fit.**
- **Note:** the GitHub Brain Dump **write workflow should be verified operationally rather than assumed.**

## 15. Open decisions register (undecided — NOT implied requirements)

The following are explicitly **undecided** and should not be treated as settled:

- Exact dashboard widgets / layout
- Nutrition app boundary and whether it is the first standalone app
- Notification schedule / quiet hours / urgency
- Memory inspection / edit / merge / delete UI
- Timeline event criteria
- Daily briefing contents / timing
- Windows host specs / deployment
- Remote access solution
- Sync conflict resolution
- AI model routing
- Shared memory API contract
- Entity identity model
- Offline action limits
- Backup retention / storage
- App registry / discovery
- Auth between apps
- Data contracts / converters
- API version compatibility
- Installation / update strategy

## 16. Product principles / non-goals

- **No behavioral profiling.**
- **No mandatory check-ins.**
- **No autonomous research of casual interests.**
- **No exhaustive integrations now.**
- **No giant all-in-one app.**
- **No premature microservices.**
- **No hard reliance on stale inventory.**
- **Don't force rigid task completion on interests / hobbies.**

---

*End of discovery record. This document preserves the substance of the LifeOS / personal software ecosystem discovery discussion. It is discovery, not an implementation specification yet.*
