# United Educators — AI Workbench Specification

This repository defines the AI layer of the **Underwriting Workbench** (UW Workbench) being built for United Educators. It is the source of truth for what the AI does, what it does not do, and where its boundary lives with the rest of the system.

The work is split into two intentionally separated tracks. Both tracks ship in the same product, but they are designed, built, and reasoned about independently.

---

## Architecture at a Glance

```mermaid
flowchart LR
    subgraph A["Track A — Background"]
        UP[Document Upload] --> ORCH[Master Orchestrator<br/>Python]
        ORCH -->|tool| OCR[Azure Doc Intelligence<br/>Read API]
        ORCH -->|sub-agent| LLM[Claude Sonnet 4.6<br/>Microsoft Foundry]
        ORCH --> BUS[(Azure Service Bus<br/>submission.received)]
    end
    subgraph B["Track B — Foreground"]
        USER[Underwriter] <--> COMP[Chat Companion]
        COMP -.session-isolated.-> CTX[Per-page context]
    end
    BUS -.handoff.-> NET[.NET Backend]
```

**Track A — Document Ingestion Agent.** A Python orchestrator that runs OCR and LLM comprehension on uploaded submission packages, then publishes a single typed event. Stateless. Stops at the bus.

**Track B — Chat Companion.** A right-sidebar conversational assistant whose context is reset at every route boundary. Each screen exposes a small, curated set of suggestion chips wired to concrete actions, with a conversational fallback for everything else.

---

## Documentation Map

| File | Track | Audience |
|---|---|---|
| [`python_ingestion_agent.md`](./python_ingestion_agent.md) | A | Backend / Python engineers building the orchestrator |
| [`companion_capabilities.md`](./companion_capabilities.md) | B | Frontend / AI engineers and designers building the companion |

Start with this README, then read in either order. The two tracks are coupled only by the `submission.received` event; everything else is independent.

---

## Key Decisions

| Decision | Choice | Rationale |
|---|---|---|
| LLM (primary) | **Claude Sonnet 4.6** | Declared primary. ~20K tokens per submission, ~30s comprehension — right cost/quality point. Opus 4.7 reserved for deeper-reasoning sub-tasks. The runtime is provider-abstracted; alternates remain configurable. |
| LLM hosting | **Microsoft Foundry** | Tenant isolation, parity with the client's Azure security posture. |
| OCR | **Azure Document Intelligence (Read API)** | Mature OCR with table structure; aligns with Azure-centric stack. |
| Event bus | **Azure Service Bus** | Pub/sub topology already used by the .NET backend. |
| Track A scope boundary | **Service Bus publish** | Salesforce duplicate checks and database writes are owned by .NET, not Python. |
| Orchestrator framework | **LangGraph + MCP** | Graph-based runtime with a standardized tool protocol. See [`python_ingestion_agent.md`](./python_ingestion_agent.md) §4.1. |
| Suggestion engine (Track B) | **Hybrid: config-driven chips + LLM fallback** | Predictable on the common path; conversational where it matters. |
| Session model (Track B) | **Per-route isolation** | Conversation history does not bleed across screens. Enforced. |
| Agent topology (Track B) | **Single agent, route-scoped sessions** | One runtime parameterized by route. See [`companion_capabilities.md`](./companion_capabilities.md) §2. |

---

## Prototype Reference

- **Live URL:** https://united-educators-application.vercel.app/
- **Routes confirmed in the production build:** Dashboard, Submissions (list, new, detail, quote, quote preview, bind), Tasks, Portfolio, Renewals, Inbox, Approvals, Activity, Appetite, Users, Notifications.
- **Featured demo submission:** `Riverside Unified School District` / `SUB-7829`.

The prototype is the contract. Where this spec and the prototype disagree on labels, chip wording, or flow, the prototype wins until reconciled.

---

## Open Questions

These are deliberate non-decisions. They will resolve as we build, or as we confirm dependencies with adjacent teams.

**Internal — defer until usage data:**

1. **Companion memory horizon.** Per-route sessions persist for the duration of the browser session. Cross-session memory (user preferences, recurring account context) is not scoped here.
2. **Telemetry-driven chip ranking.** The current chip order per screen is curated. Adaptive ranking from user behavior is deferred until we have usage data.
3. **Document-type classification.** A pre-extraction classifier (ACORD application vs. loss run vs. schedule) would improve extraction quality but adds a step. Holding for v2 unless extraction accuracy demands it.

**External — pending confirmation from Aditya or adjacent teams:**

4. **Provider abstraction & primary model.** The runtime supports configurable providers. Sonnet 4.6 in Microsoft Foundry is the declared primary; alternates remain available for environments where vendor or tenancy constraints differ. Confirm before infrastructure lock-in.
5. **Playbook persona scope.** The personas named in §3.3 of `companion_capabilities.md` (John Michaels, Maya Khanna, Devon Carter) are conversational framings of tool calls against shared services, not distinct agents. Promoting them to autonomous sub-agents with independent reasoning loops would require an agent-to-agent protocol layer not currently in scope.
6. **FDM / LDM models.** No access to Foundry/Logical Data Models yet; these define the document-to-analytics mapping upstream of extraction. We need to align extracted fields and analytics requirements against them.
7. **Email template system.** The companion drafts broker emails on multiple screens (New Submission, Quote, Bind, Inbox, Renewals). Whether these come from a template engine or are fully LLM-generated is deferred to a later conversation.
8. **UE Database schema.** The event payload ships canonical fields and downstream mapping is .NET's concern, but the schema was not located yet. It remains a real dependency for any future field additions.

---

## Conventions

- All routes use the exact paths from the production build.
- All chip labels use the exact wording in the prototype where one exists.
- Screenshot placeholders reference `./screenshots/<screen>.png`.
- Mermaid is used for diagrams. GitHub renders these natively.
