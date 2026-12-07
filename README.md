# 📡 Strategic Intelligence — Automated Research & Briefing Engine

> **Turn scattered feeds into a structured, source-cited intelligence brief—delivered on autopilot.**

Information moves faster than anyone can read. Bookmarks pile up, RSS feeds get noisy, and manual "research time" disappears into endless browser tabs.

**Strategic Intelligence** is a domain-neutral, no-code/low-code automation pipeline that monitors the sources you trust, bundles findings by topic, synthesizes them with an LLM under strict anti-hallucination guardrails, archives every report, and delivers a single executive digest to your inbox.

Configure your topics once in a database—then let the system run for **any field**: cybersecurity, fintech, biotech, legal policy, software architecture, climate tech, or competitive intelligence.

---

## ✨ Key Capabilities

- **Database-Driven Control Plane:** Add, pause, prioritize, or reconfigure research topics without touching the workflow logic.
- **Two-Level Nested Aggregation:** Collects items across multiple sources *per topic* before AI synthesis, then compiles all topic reports into *one* unified digest.
- **Grounded, Structured AI Output:** Enforces a strict JSON `responseSchema`, low temperature, inline clickable citations pointing only to verified input URLs, and explicit *Evidence Gaps* reporting.
- **Built-In Memory & Deduplication:** Normalizes URLs into unique item keys so articles are indexed cleanly without duplicates.
- **Plug-and-Play Architecture:** Swap the orchestrator, database, LLM provider, or delivery channel independently.

---

## 🏗️ How It Works

```text
  [1. Control Plane]          [2. Collection]             [3. AI Synthesis]           [4. Delivery]
  Load Active Topics  ──▶  Resolve Topic Sources   ──▶  Aggregate Per Topic   ──▶  Persist Report
  (Airtable)               & Fetch Feeds (RSS)          & Call LLM (JSON)          & Compile Digest
                                 │                                                        │
                                 ▼                                                        ▼
                       Normalize & Deduplicate                                   Send 1 Unified Brief
                       Items into Archive                                        (Email / Slack / etc.)
```

### Why Two-Level Aggregation Matters
1. **Inner Loop (Per Topic):** A topic may pull from multiple feeds (e.g., industry blogs + preprints + news). Items are aggregated *at the topic boundary* so the AI synthesizes the full picture for that topic in one pass.
2. **Outer Loop (Per Run):** Once every active topic has generated a structured report, all reports are merged into a single clean HTML digest—no inbox spam.

---

## 🧰 Reference Stack

| Layer | Reference Tool | Role | Drop-In Alternatives |
| :--- | :--- | :--- | :--- |
| **Orchestration** | Make | Scheduling, iteration, aggregation, API calls | n8n, Zapier, Temporal, Python |
| **Database** | Airtable | Topic config, item archive, report history | NocoDB, Baserow, Supabase |
| **Discovery** | RSS Feeds | Fresh article and update ingestion | Search APIs, arXiv, webhooks |
| **AI Reasoning** | Gemini API | Grounded synthesis with JSON `responseSchema` | OpenAI, Claude, local LLMs |
| **Delivery** | Gmail / SMTP | Formatted HTML daily/weekly digest | Slack, Discord, Teams, Notion |

---

## 🗄️ Data Model

The system relies on three linked tables. Keep configuration separate from execution so non-technical teammates can manage topics safely.

### 1. `Topics` (Configuration)
| Field | Type | Purpose |
| :--- | :--- | :--- |
| `Topic` | Text | Subject to monitor (keep topics focused) |
| `Active` | Checkbox | Toggle inclusion in scheduled runs |
| `Priority` | Number (1–5) | Relative importance when scoping runs |
| `Research Mode` | Single Select | `Daily` (monitoring) vs. `Deep` (analytical synthesis) |
| `Keywords` | Long Text | Key terms, entities, and guiding questions |
| `Sources` | Multi-Select / Relation | Feeds assigned to this topic |
| `Source Config` | Text / JSON | Topic-specific parameters (e.g., feed tags or query slugs) |
| `Last Researched` | Date | Timestamp of last completed run |

### 2. `Items` (Deduplicated Archive)
| Field | Type | Purpose |
| :--- | :--- | :--- |
| `Title` | Text | Original article or item title |
| `URL` | URL | Source link |
| `Source` | Single Select | Origin feed or publisher |
| `Published Date` | Date | Original publication timestamp |
| `Description` | Long Text | Excerpt or abstract |
| `Assigned Topics` | Relation | Links back to `Topics` |
| `Item Key` | Text (Unique) | Normalized URL (`lower(trim(url))`) for deduplication |

### 3. `Reports` (Synthesized Output)
| Field | Type | Purpose |
| :--- | :--- | :--- |
| `Report Title` | Text | Generated title (e.g., `Topic (YYYY-MM-DD)`) |
| `Topic` | Relation | Link to `Topics` |
| `Date` | Date | Generation timestamp |
| `Research Type` | Single Select | `Daily` / `Deep` |
| `Summary` | Long Text | Executive summary with inline source links |
| `Full Report` | Long Text | Structured deep dive with inline source links |
| `Status` | Single Select | `Pending` / `Complete` / `Failed` |

---

## 🤖 AI Contract & Guardrails

Rather than treating the LLM like a chatbot, treat it like a **typed microservice**:

- **Structured Output (`responseSchema`):** Guarantees predictable fields (`executive_summary`, `full_report`) so downstream parsers never break.
- **Low Temperature (`0.3`):** Keeps synthesis factual and consistent.
- **Strict Grounding:** Prohibits fabricating URLs, statistics, or claims not present in the collected payload.
- **Inline Clickable Citations:** Every key claim links directly back to its exact source URL on the article title.
- **Transparent Gaps:** Forces an explicit *Evidence Gaps & Limitations* section when feeds lack relevant coverage.

### Reusable System Instruction
```text
You are a senior research analyst specializing in [SPECIALTY / DOMAIN].
Synthesize the supplied items into a rigorous, evidence-based briefing tailored for [TARGET_AUDIENCE].
Whenever referencing an item, embed a clickable link on its title using the exact URL provided in the input data.
Never invent facts, metrics, dates, or URLs. If the supplied items have limited relevance to the topic, state that transparently and clearly separate direct evidence from transferable insights.
Return valid JSON only.
```

### Reusable User Prompt
```text
Research topic: [TOPIC]
Research mode: [RESEARCH_MODE]
Keywords & focus: [KEYWORDS_OR_QUESTIONS]

Collected items:
[SERIALIZED_ITEMS_JSON]

Analyze the collected items and return a JSON object with:

1. executive_summary:
A concise 3–5 sentence overview of the main takeaways and relevance to the topic. Reference key items inline with clickable links on their exact title and date.

2. full_report:
A well-structured report using uppercase section headers and "• " bullet points separated by blank lines. Include:
- KEY DEVELOPMENTS: Major updates, releases, or findings with inline source links.
- DOMAIN APPLICATIONS: Concrete implications and practical uses for [SPECIALTY / DOMAIN].
- STRATEGIC RECOMMENDATIONS: Actionable next steps tied directly to cited evidence.
- EVIDENCE GAPS & LIMITATIONS: Explicitly state where collected items lack depth or direct relevance.
```

### Response Schema
```json
{
  "type": "OBJECT",
  "required": ["executive_summary", "full_report"],
  "properties": {
    "executive_summary": { "type": "STRING" },
    "full_report": { "type": "STRING" }
  }
}
```

---

## 🚀 Quick Start

### Prerequisites
- Workflow automation account (e.g., Make, n8n)
- Database workspace (e.g., Airtable)
- AI provider API key (e.g., Google AI Studio / Gemini API)
- Delivery account (e.g., Gmail / SMTP / Slack)
- At least 1–2 working RSS feeds or API endpoints

### Setup Steps
1. **Create the Data Store:** Build the `Topics`, `Items`, and `Reports` tables matching the schema above, and add 1–2 active test topics.
2. **Import the Blueprint:** Create a new scenario in your orchestrator and import the workflow blueprint.
3. **Reconnect Credentials:** Re-link your database, AI API key header, and email connections through your platform's secure credential vault.
4. **Update IDs & Prompts:** Point all database modules to your base/table IDs and customize `[SPECIALTY / DOMAIN]` and `[TARGET_AUDIENCE]` in the AI prompt.
5. **Verify Loop Boundaries:** Confirm your inner aggregator closes on the **Sources Iterator** (per topic) and your outer text aggregator closes on the **Topics Search** (per run).
6. **Run a Manual Test:** Execute once with 1–2 topics and verify the acceptance checklist below before enabling the schedule.

---

## ✅ Pre-Flight Acceptance Checklist

- [ ] **Security:** Zero API keys, OAuth tokens, or private emails hardcoded in exported blueprints.
- [ ] **Filtering:** Only `Active` topics are processed.
- [ ] **Resilience:** Unrecognized or failing feeds are skipped/ignored gracefully without crashing the entire run.
- [ ] **Aggregation:** Inner loop bundles all sources for one topic; outer loop compiles all topics into one digest.
- [ ] **AI Integrity:** JSON parses cleanly, links use exact source URLs, and links render as clickable in the final email.
- [ ] **Persistence:** `Reports` records save before delivery and are marked `Complete` only on valid runs.

---

## 🔄 Adapting to a New Domain

Because orchestration and business logic are decoupled from configuration, pivoting this system takes minutes:

1. **Swap `Topics` & Feeds:** Replace RSS URLs/tags with authoritative sources for the new field (standards bodies, preprint servers, trade journals, release notes).
2. **Tune the Persona:** Update `[SPECIALTY / DOMAIN]` and `[TARGET_AUDIENCE]` in the system prompt.
3. **Adjust the Lens:** Rename the `DOMAIN APPLICATIONS` section to match the decisions your readers make (e.g., *Clinical Impact*, *Regulatory Risk*, *Developer Productivity*).
4. **Pick the Channel:** Route the outer digest to email, Slack, Discord, or an internal wiki.

---

## 🛠️ Maintenance & Operations

- **Prune regularly:** Archive stale topics and retire low-signal feeds.
- **Audit citations:** Periodically spot-check that links and claims remain faithful to source material.
- **Watch quotas:** Monitor AI token usage, RSS rate limits, and orchestrator operation counts.
- **Version blueprints:** Export a sanitized backup after major prompt or routing updates.

---

## 📚 Reference Documentation

- **Make Help Center:** https://www.make.com/en/help
- **Airtable Support:** https://support.airtable.com/
- **Gemini API Docs:** https://ai.google.dev/gemini-api/docs
- **Google AI Studio:** https://aistudio.google.com/