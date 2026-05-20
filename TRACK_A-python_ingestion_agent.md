# Track A — Document Ingestion Agent

## 1. Purpose

When an underwriter uploads a submission package on `/submissions/new`, this agent reads what is in the documents and tells the rest of the system what it found. It does that, and nothing more.

The agent is stateless. It owns comprehension, not persistence.

---

## 2. Scope

**In scope.**
1. Receive a document package from the upload handler.
2. Run OCR via Azure Document Intelligence.
3. Comprehend the extracted text using Claude Sonnet 4.6 hosted in Microsoft Foundry.
4. Produce a typed JSON payload.
5. Publish a `submission.received` event to Azure Service Bus.

**Out of scope** (owned by the .NET backend).
- Salesforce duplicate / member-of-record check.
- UE database reads and writes.
- Member or submission record creation.
- UI population of extracted fields.

This boundary is intentional. The Python agent is a comprehension service; persistence and CRM integration live downstream.

---

## 3. Architecture

```mermaid
flowchart TD
    A[UI · /submissions/new<br/>Document upload] -->|HTTP POST| B[Coordinator]
    B -->|step 1| C[OCR<br/>Azure Document Intelligence]
    C -->|text + structure + confidence| B
    B -->|step 2| D[Classification<br/>doc type per file]
    D -->|types| B
    B -->|step 3| E[Rule-based mapping<br/>per-type field rules]
    E -->|partial fields + gaps| B
    B -->|step 4 if gaps| F[Extraction Sub-Agent<br/>Claude Sonnet 4.6 · Microsoft Foundry]
    F -->|filled fields| B
    B -->|validate · sign · publish| G[(Azure Service Bus<br/>topic: submission.received)]
    G -.subscribe.-> H[.NET Backend]
```

![New submission upload screen](./screenshots/new-submission-upload.png)

### 3.1 Pipeline as composition

The coordinator does not perform OCR, classification, or extraction itself. It sequences four discrete capabilities, each of which can be deployed, scaled, and replaced independently:

| Step | Capability | Responsibility |
|---|---|---|
| 1 | **OCR** | Recognize text and bounding boxes from each document blob. Returns text plus per-field confidence. |
| 2 | **Classification** | Identify each document's type — ACORD application, loss run, schedule, supplemental, cover letter — to route Step 3. |
| 3 | **Rule-based mapping** | Map raw key-value pairs to typed domain fields where deterministic rules suffice (per document type). Returns partial fields and identifies gaps. |
| 4 | **LLM completion** | Fill the gaps Step 3 could not. The Extraction Sub-Agent (§5) handles fields that need comprehension rather than rules. |

This separation matters:
- **Provider swaps** — OCR vendor change, model upgrade, new classifier — touch one capability, not the whole pipeline
- **Confidence scores from Steps 1–3** inform whether Step 4 is even needed
- **Independent scaling** — each capability runs as its own Azure Function in the target deployment, so traffic spikes on one do not propagate

The coordinator's responsibility is sequencing, error handling, and producing the final event — not comprehension.

---

## 4. Coordinator Design

The coordinator is a single Python process that exposes two kinds of internal capabilities to its graph:

- **Tools** — deterministic, side-effect-free callables (e.g., OCR).
- **Sub-agents** — LLM-backed steps with a system prompt and an output contract.

This separation matters because tools can be unit-tested in isolation and sub-agents can be versioned and rolled forward independently of orchestration logic.

### 4.1 Framework & Protocol Choice

The coordinator is built on two deliberate choices: **LangGraph** as the runtime, and **MCP (Model Context Protocol)** as the preferred tool interface where it applies.

**LangGraph.** A coordinator over discrete capabilities is naturally a graph — deterministic nodes (capability calls), LLM-backed nodes (the extraction sub-agent), and edges that encode control flow between them. LangGraph models this directly as a stateful graph with explicit transitions, which makes the pipeline testable in isolation and observable in production. The alternative — a free-form ReAct loop or a generic agent abstraction — gives us less control over state and is harder to reason about when something regresses. Track A's graph is small today (OCR → classify → map → extract → publish), but the same runtime hosts Track B's per-screen companion sessions, so the investment compounds.

**MCP where applicable.** The agent-facing tool boundary — anything the Extraction Sub-Agent in Track A or the companion in Track B reaches for — is preferentially expressed as MCP. This makes provider swaps low-impact: if a tool's underlying implementation is replaced, only the MCP server changes, not the graph or the prompts. Internal coordinator-to-capability calls (Steps 1–3 of the pipeline) do not need MCP; well-typed HTTP between Azure Functions is appropriate where MCP would add overhead without buying flexibility. The rule is: **MCP at agent reach, direct calls at coordinator reach.**

**What this is not.** We are not adopting LangGraph's hosted infrastructure or any LangChain Hub artifacts. The framework is the runtime; everything else — prompts, models, deployment, observability — is owned by us and lives in this repository.

### 4.2 Capability calls

Steps 1–3 of the pipeline (§3.1) are coordinator-level calls to capability services. They are not agent tools and need not be exposed via MCP. The coordinator invokes them through typed HTTP — request shape, response shape, error semantics — and threads results forward through graph state.

| Step | Call | Returns |
|---|---|---|
| 1 | OCR | text per page, bounding boxes, per-field confidence |
| 2 | Classification | document type per file |
| 3 | Rule-based mapping | partial typed fields + list of unfilled fields |

Document layout is recovered through the combination of OCR structure and downstream comprehension rather than through upfront templating. This keeps each capability simple and lets the pipeline handle the heterogeneous mix typical of broker submissions (ACORD applications, loss runs, schedules, supplementals, cover letters).

### 4.3 Sub-Agents

| Sub-Agent | Model | Responsibility |
|---|---|---|
| `extraction` | Claude Sonnet 4.6 (Microsoft Foundry) | Read OCR text, return three canonical fields as JSON. |

**Why Sonnet 4.6 and not Opus 4.7.** Typical packages are 10–12 documents, ~20K tokens, ~30s comprehension. Sonnet 4.6 handles this reliably at a lower cost/latency point. Opus 4.7 is held in reserve for downstream reasoning tasks in Track B (loss summarization, referral threshold analysis) where reasoning depth matters more than throughput.

---

## 5. Extraction Sub-Agent

### 5.1 System Prompt

```
You are an underwriting comprehension assistant for United Educators.

You will receive raw OCR text from a single submission package, which may
include ACORD applications, loss runs, schedules, supplementals, and broker
cover letters in any order.

Return EXACTLY three fields as a JSON object matching the provided schema:
  1. account_name    — the legal entity name of the applicant.
  2. effective_date  — the requested effective or need-by date (YYYY-MM-DD).
  3. products_list   — coverage lines explicitly requested in the text.

Rules:
  • Return null for any field that cannot be determined with high confidence.
  • Never invent products that are not stated in the text.
  • Do not include markdown, prose, or commentary. JSON only.
```

Prompts are **versioned** (`extraction_v1`, `extraction_v2`, …). The active version is included in every published event so that downstream consumers can correlate extractions to the prompt that produced them.

### 5.2 Output Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "account_name":   { "type": ["string", "null"] },
    "effective_date": { "type": ["string", "null"], "format": "date" },
    "products_list":  { "type": "array", "items": { "type": "string" } }
  },
  "required": ["account_name", "effective_date", "products_list"],
  "additionalProperties": false
}
```

Validation runs in the coordinator before the event is published. Schema failures do not crash the pipeline — they ship as a failed event so the underwriter sees the result rather than the absence of one (see §6).

---

## 6. Event Contract

**Topic:** `submission.received`
**Bus:** Azure Service Bus
**Serialization:** JSON

```json
{
  "eventId": "8f3e8a3d-a1d4-4b7e-9c2f-6b3a82e3d4e1",
  "occurredAt": "2026-05-19T22:00:00Z",
  "eventType": "submission.received",
  "sourceJobId": "job_98xZ1",
  "promptVersion": "extraction_v1",
  "modelVersion": "claude-sonnet-4-6",
  "extractionStatus": "ok",
  "data": {
    "accountName": "Riverside Unified School District",
    "effectiveDate": "2026-07-01",
    "products": ["General Liability", "Property", "Cyber"]
  }
}
```

Field notes:

- **`eventId`** is derived deterministically from `sourceJobId` so that retries by the coordinator do not generate duplicate events on the .NET side.
- **`extractionStatus`** is one of `ok`, `partial`, `failed`. Partial and failed events still include whatever fields were recoverable in a sibling `extractionPartial` object so .NET can surface them to the underwriter for manual completion rather than discarding the submission.
- **`promptVersion`** and **`modelVersion`** make every extraction auditable. If extraction quality regresses, we know exactly which prompt and which model produced what.

---

## 7. Operational Notes

These are recommendations, brief on purpose. They are not the spec for an SRE handover; they are the minimum needed to keep the agent honest in production.

- **Observability.** Emit structured logs for each job: start/end, OCR latency, LLM latency, input/output token counts, and validation outcome. The LLM call in Step 4 emits an OpenTelemetry span using the GenAI semantic conventions (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.latency_ms`, and an estimated cost in USD). A single correlation ID spans the coordinator, each capability call, and the resulting Service Bus message.
- **Budgets.** Target end-to-end latency **under 60 seconds** and cost **under $0.30 per submission package**. Alert at 2× either threshold.
- **Confidence handling.** Low-confidence outcomes (null fields, schema failure, unusual product strings) are not blocked — they ship with status flags so the underwriter can correct them. The agent's job is to be honest about uncertainty, not to hide it.
- **Retries.** Transient OCR or LLM failures retry with exponential backoff up to three attempts. Permanent failures publish an event with `extractionStatus: "failed"` rather than crashing silently.

---

## 8. What This Agent Explicitly Does Not Do

| Concern | Owner |
|---|---|
| Salesforce duplicate / member-of-record check | .NET backend |
| UE Database read or write | .NET backend |
| Submission record creation in CRM | .NET backend |
| UI population of extracted fields | .NET backend → frontend |
| User-facing chat, suggestions, or actions | Track B (Chat Companion) |

If a feature request lands here that maps to one of these rows, it belongs in another track or another team.
