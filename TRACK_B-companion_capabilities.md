# Track B — Chat Companion Capabilities

The Chat Companion is a per-page conversational assistant that sits in the right sidebar of the Underwriting Workbench. Its job is to make the underwriter's current task faster, not to mirror the application's UI in chat form.

---

## 1. Design Principles

**1.1 Session isolation.** Each route maintains its own conversation history. Switching from `/tasks` to `/submission/SUB-7829` opens a fresh, scoped session. Intermixing context across screens degrades both relevance and user trust, so the boundary is enforced rather than encouraged.

**1.2 Hybrid suggestion engine.** Every screen exposes three or four curated **suggestion chips** that map deterministically to actions on that screen (config-driven). Anything outside those chips is handled by a conversational fallback (prompt-driven; the LLM responds in natural language against the screen's data context).

**1.3 Two distinct response modes.**

- **Agentic actions** — the companion performs a concrete operation: drafts an email, opens a workspace, runs a check, plots a chart. The user reviews and confirms before any external effect.
- **Conversational answers** — the companion responds with information grounded in the current page's data context. No side effects.

**1.4 Action confirmation.** Destructive or externally visible actions — bind, decline, send broker email, post approval — always require an explicit user confirmation. The companion drafts; the underwriter commits.

**1.5 Drafts are editable.** Anything the companion produces — emails, file notes, approval rationales — surfaces as an editable artifact, not a fait accompli.

**1.6 Default model.** Claude Sonnet 4.6 across all screens. Opus 4.7 is considered only where reasoning depth materially helps; the screens that warrant it are called out explicitly below.

**1.7 Honest about uncertainty.** When grounding context is sparse (a brand-new submission with no extraction yet, an account with no claims), the companion says so plainly rather than guessing.

**1.8 Read by default, write by exception — Draft → Confirm → Execute.** Most chips ask the companion to *read* and *narrate*: summarize a thread, plot a metric, explain a score, retrieve an excerpt. These return information; they have no side effects. A smaller subset *writes*: drafts an email, drafts a memo, applies an endorsement, pins a widget, files a referral. Every write follows the same three-step pattern: the companion produces a **draft** as an editable artifact, the underwriter **confirms**, and only then is the action **executed** against the domain. The draft has no effect until confirmation; the underwriter can edit or cancel at any point. Annotations in §3 mark each chip and action `[read]` or `[write]` so the boundary is visible per screen.

---

## 2. Agent Topology

A question worth answering before the per-screen detail: **one master agent acting as the companion across every screen, or one independent agent per screen?**

We use **one logical agent with route-scoped sessions**.

The companion is a single agent runtime — the same LangGraph runtime described in Track A §4.1 — parameterized by the current route. Each route binds the agent to a route-specific **system prompt**, **tool set**, and **conversation history**. The agent identity is one; the runtime context is many.

```
                  Companion Agent (LangGraph runtime)
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
    /tasks              /submission/:id        /quote
    prompt: tasks       prompt: review        prompt: quote
    tools: […]          tools: […]            tools: […]
    session: per-user   session: per-id       session: per-id
```

**Why not N independent agents.** Operationally expensive for no isolation benefit: N deployments, N model configurations, N drift surfaces, N places to chase a regression. The user-facing requirement — *conversation history does not bleed across screens* — is satisfied by session scoping, not by agent multiplication.

**Why not one stateful agent across all screens.** That would collapse session isolation: context from `/tasks` would carry into `/submission/:id`, exactly the behavior the design forbids. Route boundary clears the working session.

**Implication for implementation.** One codebase, one deployment, one observability surface; N system-prompt files and N tool registries. Each screen specification in §3 names the tools its session has access to.

**Read tools are always available; write tools are conditional.** The agent's tool registry on every screen contains a stable set of **read** capabilities (summarize, retrieve, score, plot) and a screen-specific set of **write** capabilities (draft an email, draft a referral, apply an endorsement, pin a widget). Read tools execute immediately; write tools always produce a draft for confirmation per §1.8. This separation is enforced at the registry level rather than left to prompt discipline — a read-only screen literally has no write tools loaded into its session.

**Playbook personas are conversational framings, not sub-agents.** §3.3 names three personas — John Michaels (Risk Review), Maya Khanna (Pricing), Devon Carter (Outreach) — for the Submission Review screen. They are *modes of the same agent*, each invoking a different combination of read tools and (in Devon's case) a write tool. They are not autonomous sub-agents with independent reasoning loops, and they do not communicate with each other. If a future iteration wants them as true sub-agents, that requires an agent-to-agent layer not currently in scope (see README Open Questions).

---

## 3. Per-Screen Capabilities

A consistent compact template is used per screen: **Purpose · Screenshot · AI Context · Suggestion Chips · Conversational Fallback · Agentic Actions**. Where a screen has unusual constraints (AI vs non-AI delineation, confirmation requirements, model escalation), they are called out under the screen itself.

---

### 3.1 Dashboard — `/`

![Dashboard](./screenshots/dashboard.png)
*Full dashboard with portfolio metrics, pinned widgets, and the companion in the sidebar.*

**Purpose.** The underwriter's home view: portfolio metrics, queue counts, recent activity.

**AI Context.** Role-aware portfolio aggregates (bind rate, open submissions, expiring renewals), master task counts, recent activity feed.

**Suggestion Chips.**
1. *Show me my overdue tasks* → navigates to `/tasks` filtered by SLA breach. `[read]`
2. *Plot placing premium by practice* → renders an SVG bar chart inline. `[read]`
3. *Show bind rate for Higher Ed* → renders a metric card with trend. `[read]`

**Conversational Fallback.** Portfolio questions ("how many charter-school submissions last quarter?"), explanations of metrics, drill-downs.

**Agentic Actions.** Generate pinnable widgets (chart, KPI card). Pin to dashboard on user confirmation. `[write]`

**Tools.** `navigation`, `portfolio_metrics.read`, `chart_renderer`, `dashboard.pin_widget`.

---

### 3.2 New Submission — `/submissions/new`

![New submission](./screenshots/new-submission.png)
*Drop-zone, file list with extraction status, right-rail form populated after extraction.*

**Purpose.** Ingest a new submission package and stage it for review.

**AI Context.** Document upload queue state, file types, extraction status, selected risk tier.

**Suggestion Chips.**
1. *Extract data from documents* → triggers Track A (Coordinator → OCR → classify → map → LLM completion). `[write]`
2. *What documents are missing for this tier?* → checks required-doc list against uploads. `[read]`
3. *Draft missing-document request email* → generates an editable broker email. `[write]`

**Conversational Fallback.** Document-type questions ("is the SOV current enough?"), tier eligibility, compliance ambiguities.

**Agentic Actions.**
- Invoke Track A pipeline on demand. `[write]`
- Cross-reference uploads against the required-document policy for the selected tier. `[read]`
- Draft outreach email for missing items. `[write]`

**AI vs non-AI on this screen.** Field population (account name, effective date, products) is the *result* of Track A and arrives via the .NET backend, not from the companion directly. The companion can explain the extraction and request a re-run; it does not write into form fields.

**Tools.** `track_a.invoke`, `submission.doc_requirements.read`, `email_drafter`.

---

### 3.3 Submission Review — `/submission/:id`

![Submission review](./screenshots/submission-review.png)
*Account information, loss history block, claims log, UW notes and actions panel.*

**Purpose.** Read, judge, and act on a single submission.

**AI Context.** The full submission JSON: account, exposures, products, extracted document summaries, loss history, claims log. The static claim-log record structure itself is provided by the database, not the LLM.

**Suggestion Chips.**
1. *Summarize Loss History* → narrative grounded in extracted loss runs. `[read]`
2. *Draft indicative quote* → opens Quote Builder with seeded values. `[write]`
3. *Run risk referral threshold check* → applies appetite rules and flags exceptions. `[read]`

**Conversational Fallback.** Open questions about the account, comparisons to similar accounts in portfolio, exposure analysis.

**Agentic Actions — specialist playbooks.** Each playbook is a conversational mode of the same agent (see §2), not a distinct sub-agent.

| Playbook | Persona | Responsibility | Mode |
|---|---|---|---|
| Risk Review | `John Michaels` | Scan submission against appetite guidelines, flag exceptions. | `[read]` |
| Pricing | `Maya Khanna` | Validate rate paths and target loss ratios. | `[read]` |
| Outreach | `Devon Carter` | Draft broker correspondence keyed to file gaps. | `[write]` |

**AI vs non-AI on this screen.** Loss history *summarization* is AI. The claim detail *log itself* is not — it is a structured database record rendered as-is. The suggestion chips and playbooks are AI; the underlying record display is not.

**Model escalation.** Sonnet 4.6 is the default. Consider Opus 4.7 for Loss History Comprehension when the submission package exceeds ~50K tokens or contains five or more years of claims — the deeper reasoning materially improves the resulting narrative.

**Tools.** `submission.read`, `loss_history.summarize`, `appetite_rules.read`, `playbook.risk_review`, `playbook.pricing`, `playbook.outreach`, `email_drafter`, `navigation`.

---

### 3.4 Quote Builder & Preview — `/submission/:id/quote`, `/submission/:id/quote/preview`

![Quote builder](./screenshots/quote-builder.png)
*Coverage configuration, premium roll-up, endorsement picker.*

**Purpose.** Configure coverages, limits, retentions, and endorsements; price; preview the formal quote.

**AI Context.** Current quote state (products, limits, retentions, endorsements added), rate path, target premium, underlying appetite guidance for the account.

**Suggestion Chips.**
1. *Summarize the quote* → human-readable rollup with deltas versus expiring terms. `[read]`
2. *Suggest endorsements based on the loss profile* → ranked list keyed to claims history. `[read]`
3. *Draft an approval rationale* → memo for the approvals queue. `[write]`

**Conversational Fallback.** Why a rate is what it is, what a specific endorsement does, comparisons against the appetite envelope.

**Agentic Actions.**
- Add or remove endorsements with one-click application (always reversible). `[write]`
- Generate the approval rationale and post it to `/approvals` on confirmation. `[write]`

**Tools.** `quote.read`, `quote.update`, `endorsement.catalog.read`, `endorsement.apply`, `appetite_rules.read`, `approval.draft_rationale`.

---

### 3.5 Bind Policy — `/submission/:id/bind`

![Bind policy](./screenshots/bind.png)
*Final terms snapshot, subjectivities checklist, confirm-to-bind affordance.*

**Purpose.** Convert an approved quote into a bound policy.

**AI Context.** Approved quote, broker confirmation status, outstanding subjectivities.

**Suggestion Chips.**
1. *Summarize what we are binding* → final terms snapshot. `[read]`
2. *Check outstanding conditions* → enumerates open subjectivities. `[read]`
3. *Draft bind confirmation* → broker email plus internal note. `[write]`

**Confirmation is mandatory.** No bind ships without explicit user confirmation in the chat. The bind action itself is `[write]`, gated.

**Tools.** `quote.read`, `subjectivities.read`, `email_drafter`, `bind.execute` *(gated by confirmation)*.

---

### 3.6 Tasks — `/tasks`

![Tasks](./screenshots/tasks.png)
*Task queue with SLAs, priority bands, and natural-language filter input.*

**Purpose.** Worklist with priorities and SLAs.

**AI Context.** Active task list, SLAs, priority levels, related submission IDs.

**Suggestion Chips.**
1. *Sort by critical priority* → re-orders the table. `[read]`
2. *Draft update for SUB-7829* → opens task with seeded note. `[write]`
3. *Show tasks expiring today* → filters by SLA. `[read]`

**Conversational Fallback.** Natural-language navigation: *"take me to SUB-7829"*, *"show me everything for Riverside this week"*.

**Agentic Actions.** Direct table filter manipulation; deep-link navigation into submissions. `[read]`

**Tools.** `task.list`, `task.filter`, `task.write`, `navigation`.

---

### 3.7 Approvals — `/approvals`

![Approvals](./screenshots/approvals.png)
*Pending items grouped by approval reason.*

**Purpose.** Items needing senior sign-off.

**AI Context.** Pending approval requests with rationale, authority limits, originating submissions.

**Suggestion Chips.**
1. *What needs an approver?* → summary grouped by reason (premium authority, appetite exception, etc.). `[read]`
2. *Draft an approval note* for the highlighted item. `[write]`
3. *Show items breaching authority thresholds.* `[read]`

**Confirmation required for approve/decline.** The companion drafts the rationale; the underwriter commits the decision. The approve/decline action itself is `[write]`, gated.

**Tools.** `approval_queue.read`, `authority_thresholds.read`, `approval.draft_rationale`, `approval.decide` *(gated by confirmation)*.

---

### 3.8 Portfolio — `/portfolio`

![Portfolio](./screenshots/portfolio.png)
*Aggregate views across members, geographies, segments, and years.*

**Purpose.** Aggregate view across members, geographies, segments, years.

**AI Context.** Portfolio slicers and the current cut.

**Suggestion Chips.**
1. *Plot premium by member* → bar chart. `[read]`
2. *Compare bind rate by segment* → grouped bars. `[read]`
3. *Flag concentrations above policy* → table with thresholds applied. `[read]`

**Agentic Actions.** Generate charts; pin to the dashboard on confirmation. `[write]`

**Tools.** `portfolio_metrics.read`, `chart_renderer`, `dashboard.pin_widget`.

---

### 3.9 Renewals — `/renewals`

![Renewals](./screenshots/renewals.png)
*Renewal pipeline with expiry dates, ownership, and risk signals.*

**Purpose.** Upcoming renewals with status, ownership, and risk signals.

**AI Context.** Renewal pipeline, expiring dates, prior-year terms.

**Suggestion Chips.**
1. *Show renewals expiring in 60 days.* `[read]`
2. *Summarize year-over-year movement for SUB-7829.* `[read]`
3. *Draft renewal outreach for high-priority renewals.* `[write]`

**Tools.** `renewal.pipeline.read`, `prior_year_terms.read`, `email_drafter`.

---

### 3.10 Inbox — `/inbox`

![Inbox](./screenshots/inbox.png)
*Broker thread, attachment list, drafted-reply card.*

**Purpose.** Broker correspondence and internal threads.

**AI Context.** Current thread, attached documents, prior responses.

**Suggestion Chips.**
1. *Summarize this thread.* `[read]`
2. *Summarize unread.* `[read]`
3. *Draft a follow-up reply.* `[write]`

**Agentic Actions.** Drafted reply is editable inline; nothing sends without explicit confirmation. Auto-files a task if no broker response is received within the configured window. `[write]`

**Tools.** `thread.read`, `email_drafter`, `task.write`.

---

### 3.11 Activity Timeline — `/activity`

![Activity timeline](./screenshots/activity.png)
*Audit trail entries grouped by day.*

**Purpose.** Audit trail of system and user actions (90-day retention).

**AI Context.** Activity entries within the retention window.

**Suggestion Chips.**
1. *Summarize today's activity.* `[read]`
2. *Show all approvals this week.* `[read]`
3. *Find activity for SUB-7829.* `[read]`

This screen is read-only by design. No agentic actions, no write tools loaded.

**Tools.** `activity_log.read`.

---

### 3.12 Appetite Rules — `/appetite`

> **Status.** Not directly demonstrable in the current demo build. The route is implemented but gated to `lead` (UW Manager) and `director` (UW Director) roles; the demo's default user is `sr-uw`. The screen exists in the bundle and the companion design below holds. Related capabilities — *Run risk referral threshold check* (§3.3) and the *Explain the rule that triggered* chip below — surface the same rule engine through screens that are accessible.

**Purpose.** The rule book — what United Educators will and will not write.

**AI Context.** Appetite rules, override history, current overrides.

**Suggestion Chips.**
1. *Summarize the rule book.* `[read]`
2. *Show recent appetite exceptions.* `[read]`
3. *Explain the rule that triggered for SUB-7829.* `[read]`

**Model escalation.** Consider Opus 4.7 for *Explain the rule that triggered* when the rule chain involves three or more nested conditions — the explanation quality is materially better.

**Tools.** `appetite_rules.read`, `appetite_rules.write` *(director role only)*.

---

## 4. Cross-Cutting Concerns

**Chip ranking.** The order shown per screen is deliberately curated. Adaptive ranking based on user behavior is feasible but deferred until we have telemetry; the static order is meaningful and stable.

**Streaming.** Conversational responses stream token-by-token to keep the interface responsive. Drafted artifacts (emails, memos) stream into a dedicated editable card rather than the chat transcript so they are easy to act on.

**Fallback when grounding is thin.** When the companion has insufficient context to answer well, it says so directly and offers the closest agentic action it can perform.

**Session expiry.** Per-route sessions persist for the duration of the browser session. They do not survive a hard reload. Cross-session persistence (user preferences, recurring account context) is intentionally out of scope for this iteration.

**Two tracks, one event.** The only coupling between the Chat Companion (Track B) and the Document Ingestion Agent (Track A) is the `submission.received` event. The companion reads the resulting submission record through the .NET backend like any other client; it does not call the coordinator directly.

---

## 5. Production-Grade Concerns

These are the operational properties the companion runtime must hold to ship safely. They are not optional add-ons; they are integral to the design.

**Safety.** Inbound user text passes through prompt-injection pattern detection and a content-safety check before reaching the LLM. Outbound responses are checked for language indicating the agent attempted to act outside its read-only contract ("I have approved…", "I have bound…"). Failures route to a fixed refusal path with a brief explanation, not a silent drop.

**Online evaluation.** Every response is scored on three axes: **groundedness** (claims supported by the retrieved context), **answer relevance** (response addresses the question), and **context relevance** (retrieved documents were on-topic). Scores attach to the response and persist for trend analysis. Low scores do not block the response — they surface in observability for later review. A lightweight LLM judge (a smaller model) computes groundedness; the other two are heuristic keyword-overlap measures.

**Conversation audit.** Every turn — user, assistant, tool result — persists to an append-only audit log with: model used, prompt and completion token counts, latency, tool calls with arguments and results, evaluation scores, finish reason, estimated cost in USD, and PII-scrubbed content. Retention is 90 days. The log is the source of truth for compliance, debugging, and feedback-driven prompt iteration.

**Feedback.** Thumbs up/down on any assistant turn writes to the audit log alongside that turn. Positive turns are exportable as prompt/response pairs for future fine-tuning or preference datasets. Negative turns surface in the quality dashboard for prompt or tool-registry review.

**Prompt versioning.** System prompts are versioned (`v1`, `v2`, …). A small fraction of traffic can be routed to a new version via deterministic per-user bucketing — the same user always gets the same version — for A/B testing without surprising any individual underwriter mid-session. The active version is persisted with every audit row so that quality regressions can be traced to the prompt that caused them.

**Rate limiting.** Per-user caps on requests-per-minute, requests-per-hour, requests-per-day, maximum prompt length in characters, and maximum conversation turns per session. Enforced at the gateway and at the runtime. Exceeded limits return HTTP 429 with a `Retry-After` header.

**Observability.** Every LLM call emits an OpenTelemetry span using the GenAI semantic conventions: `gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.latency_ms`, and an estimated cost in USD. Tool calls emit child spans. A single correlation ID spans the companion request, every tool call, and the underlying provider call — so a slow turn can be traced end to end without log archaeology.

**Quality targets and alert thresholds** (initial — to be tightened with usage data):

| Metric | Target | Alert |
|---|---|---|
| Groundedness (response-weighted) | ≥ 0.85 | < 0.70 |
| Answer relevance | ≥ 0.80 | < 0.60 |
| Time-to-first-token (P50) | ≤ 1.5 s | > 3 s |
| Full response completion (P95) | ≤ 8 s | > 15 s |
| Safety-block rate | < 2% | > 10% |
| Human positive-feedback rate | ≥ 80% | < 65% |
| Tool success rate | ≥ 95% | < 85% |
| Daily cost (demo cohort) | < $50 / day | > $200 / day |
