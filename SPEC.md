# SPEC: White-Label AML Screening Adjudication Copilot

Status: initial / v0
Owner: Noman
Purpose: a buildable scope spec for an AI copilot that adjudicates AML screening hits
for regulated forex/CFD brokers, delivered white-label across multiple broker tenants.

This is a spec-driven document. It defines WHAT to build and the contracts between parts.
It does not prescribe every implementation detail; those are decided during the build.

---

## 1. Problem and goal

Regulated brokers must screen every new client against sanctions, PEP, and adverse-media
lists at onboarding. The screening vendor raises a "hit" whenever a name resembles a listed
entity. Most hits are false positives (common names, transliteration, wrong date of birth),
and a human analyst clears each one by hand and documents why.

Goal: automate that review. For each hit, recommend a disposition (clear or escalate),
a confidence score, and a written, auditable rationale. Auto-clear high-confidence false
positives; route everything else to a human with the case pre-assembled.

Hard rule: the engine never auto-approves a true match. A human stays on every genuine risk.

Success is measured on a labelled eval set: precision and recall of the recommendations,
with a false negative (a real sanctioned entity cleared) treated as far costlier than a
false positive.

---

## 2. Scope

In scope (v0):
- Ingest screening hits in a simulated vendor payload (ShuftiPro/Sumsub shape).
- Real sanctions and PEP data via OpenSanctions (self-hosted).
- Synthetic applicant population with realistic false-positive patterns.
- Matching layer that produces candidate entities and match features.
- Adjudication agent: context assembly, reasoning, structured disposition.
- Analyst review UI: queue, case detail, approve/override, audit trail.
- White-label multi-tenancy: per-tenant config, rules, thresholds, branding.
- Eval harness: labelled hit set, precision/recall, free-vs-stronger model comparison.
- Dockerized, deployable to a live URL.

Out of scope (v0):
- Real vendor integration or real customer PII.
- Document/ID verification and liveness (the vendor does this, upstream).
- Transaction monitoring (post-onboarding, different problem).
- Full case management and SAR filing.
- Production auth, RBAC, and security hardening (stub only).

---

## 3. White-label architecture

One engine serves many broker tenants. Nothing about a tenant is hard-coded; everything
tenant-specific lives in config and is loaded at runtime.

A tenant controls:
- Branding: name, logo, primary color (applied to the UI).
- Jurisdiction: drives which rule pack applies (CySEC, FCA, FSCA, offshore).
- Thresholds: the confidence cut-offs for auto-clear and escalate.
- Enabled lists: any subset of sanctions, PEP, adverse media.
- Screening vendor: which payload shape to expect (simulated).

Example tenant config (`config/tenants.yaml`):

```yaml
tenants:
  naqdi:
    name: "Naqdi Global"
    jurisdiction: CySEC
    branding:
      logo: naqdi.svg
      primary_color: "#0A7D4B"
    thresholds:
      auto_clear_fp_above: 0.85   # FP likelihood above this clears automatically
      escalate_fp_below: 0.60     # below this always goes to a human
    lists: [sanctions, pep, adverse_media]
    screening_vendor: shuftipro
  investia:
    name: "Investia"
    jurisdiction: FSCA
    branding:
      logo: investia.svg
      primary_color: "#1C4E80"
    thresholds:
      auto_clear_fp_above: 0.90
      escalate_fp_below: 0.70
    lists: [sanctions, pep]
    screening_vendor: sumsub
```

Every request, record, and audit entry carries a `tenant_id`. The same code path serves all
tenants; config is the only thing that differs. This is the white-label pattern: one codebase,
per-tenant variants, the same model you ran at Naqdi/Investia moved to the compliance layer.

---

## 4. System architecture

Pipeline, one direction, with a single decision branch:

```
Screening hit (simulated vendor payload)
        -> FastAPI ingestion + Pydantic validation
        -> Matching layer (rapidfuzz + OpenSanctions/yente)
        -> Adjudication agent (LLM, swappable)
        -> Decision: confident false positive?
             yes -> auto-clear, reason logged
             no  -> analyst review queue
        -> Audit log (every step, every tenant)
```

Components:
- `api/` FastAPI app: ingestion endpoint, queue endpoints, decision actions.
- `matching/` candidate search + feature extraction (name score, DOB match, country match).
- `agent/` the adjudication agent: context assembly, prompt, structured output, model adapter.
- `data/` OpenSanctions loader and the entity store.
- `tenants/` config loader and per-tenant rule packs.
- `eval/` labelled dataset and the metrics harness.
- `ui/` the analyst dashboard.
- `audit/` append-only decision log.

---

## 5. Data integration: OpenSanctions (open-source database)

OpenSanctions is the open dataset of sanctioned entities, PEPs, and criminal figures. It
replaces the paid screening feed (World-Check, Dow Jones) that a real broker would license.

Two integration modes; use both.

### 5a. Bulk data (the entity store)
Download the `default` collection and load it into PostgreSQL.

- `targets.simple.csv` flat table, one row per entity. Start here.
- `entities.ftm.json` full FollowTheMoney format, one JSON object per line. Richer: aliases,
  positions, topics, relationships.

Base URL: `https://data.opensanctions.org/datasets/latest/default/<file>`

For development, start with the smaller `sanctions` collection or a single source, then scale.

Key fields for matching: `name`, `aliases`, `birth_date`, `countries`, `schema` (Person,
Company, ...), and `topics` (`sanction`, `role.pep`, `crime`, `role.rca`, `poi`). The `topics`
field decides whether a hit is a hard sanctions block or a softer PEP flag.

### 5b. yente (the matching API)
yente is the official open-source OpenSanctions API. Run it in Docker against the bulk data.
It provides fuzzy entity matching so the pipeline does not match a million names by hand.

Entity match request:

```
POST http://localhost:8000/match/default
{
  "queries": {
    "q1": {
      "schema": "Person",
      "properties": {
        "name": ["Maria Santos"],
        "birthDate": ["1975-03-12"],
        "country": ["br"]
      }
    }
  }
}
```

Returns scored candidate matches. The pipeline takes these candidates, computes its own
features (rapidfuzz name similarity, DOB delta, country match), and hands the bundle to the
agent as the "hit".

---

## 6. Available API integrations

What you can actually integrate, with cost and whether it is required.

| Integration | Purpose | How | Cost | v0 |
|---|---|---|---|---|
| OpenSanctions bulk data | Sanctions/PEP/adverse-media entities | Download CSV/JSON | Free | Required |
| yente (self-hosted) | Fuzzy entity matching API | Docker, /match and /search | Free | Required |
| LLM provider | The adjudication brain | HTTP API, swappable adapter | Free tier or paid | Required |
| Simulated vendor webhook | Incoming screening hits | Replicate ShuftiPro/Sumsub payload shape | Free | Required |
| GDELT or NewsAPI | Adverse-media articles | HTTP API | GDELT free, NewsAPI free tier | Optional |
| OpenCorporates | Company (KYB) entities | HTTP API | Free tier | Optional |

LLM provider options (make the model swappable from day one):
- Gemini (free tier) via `google-genai`.
- Local model via Ollama, OpenAI-compatible endpoint, zero cost.
- OpenAI or Anthropic, paid, for the quality-comparison arm of the eval.

Do not integrate a real KYC/AML vendor. Simulate ShuftiPro and Sumsub by replicating their
published webhook payload shapes. This is deliberate: no real PII, and it is the correct
architecture for a proof of concept.

---

## 7. UI

Primary UI is a web analyst dashboard. Build it fast in Streamlit first to validate the
pipeline, then rebuild in Next.js + Tailwind + shadcn/ui for the white-label look.

The UI is tenant-themed: logo and primary color come from the active tenant's config.

### Screen 1: Review queue
The analyst's home. A table of open hits for the active tenant.
- Columns: applicant name, matched entity, hit type (sanction/PEP/adverse), confidence,
  AI recommendation, status, age.
- Filters: tenant, status (open/escalated/cleared), hit type.
- Sort by confidence or age. Click a row to open the case.

### Screen 2: Case detail
Where the analyst resolves one hit. The core screen.
- Side by side: the applicant (name, DOB, nationality) vs the matched entity (name, aliases,
  DOB, countries, topics, source lists).
- Match features: name similarity score, DOB match yes/no, country match yes/no.
- AI panel: recommendation (clear / escalate), confidence, and the written rationale with
  the sources it cited. Model used is shown.
- Actions: Approve recommendation, Override (with a required reason), Escalate.
- Audit trail for this hit, inline.

### Screen 3: Tenant admin
Edit a tenant's config without touching code.
- Branding (logo, color), jurisdiction, enabled lists, thresholds, vendor.
- Shows the live auto-clear and escalate cut-offs.

### Screen 4: Dashboard (optional, v0.5)
Operational metrics per tenant: hit volume, auto-clear rate, escalation rate, median time to
decision, and eval precision/recall.

Note: because the backend is a clean API, a mobile analyst companion (approve/escalate on the
go, push on new escalations) is a natural later addition that would play to an Android/KMP
background. Out of scope for v0, listed here as a direction.

---

## 8. Data model

Core entities. Every record carries `tenant_id`.

- Tenant: id, name, jurisdiction, branding, thresholds, enabled_lists, vendor.
- Applicant: id, tenant_id, full_name, dob, nationality, country, created_at, source_ref.
- ScreeningHit: id, tenant_id, applicant_id, matched_entity_id, entity_name, entity_topics,
  name_score, dob_match, country_match, raw_payload, status, created_at.
- Disposition: id, hit_id, recommendation, fp_confidence, rationale, sources, model_used,
  decided_by (ai | human), final_decision, override_reason, created_at.
- AuditLog: id, tenant_id, hit_id, actor, action, detail, timestamp (append-only).

Status values for a hit: open, auto_cleared, escalated, approved, overridden.

---

## 9. Adjudication flow

1. A hit arrives (simulated vendor payload) at the ingestion endpoint.
2. Matching layer confirms/enriches the matched entity and computes features.
3. Agent assembles context: applicant, matched entity, features, hit type, tenant rule pack.
4. Agent returns a structured disposition: recommendation, fp_confidence (0-1), rationale,
   cited sources.
5. Apply the tenant's thresholds:
   - fp_confidence above `auto_clear_fp_above` and NOT a sanctions true-match -> auto-clear.
   - otherwise -> escalate to the queue.
6. A sanctions topic match is never auto-cleared on a strong identity match, regardless of
   confidence. This is the hard rule, enforced in code, not left to the model.
7. Every step writes to the audit log.

Structured output contract (the agent must return this, validated by Pydantic):

```json
{
  "recommendation": "clear | escalate",
  "fp_confidence": 0.0,
  "rationale": "string, cites which features drove the decision",
  "sources": ["entity id or list name"],
  "hit_type": "sanction | pep | adverse_media"
}
```

---

## 10. Tech stack

Python 3.12 + uv. FastAPI + Pydantic. PydanticAI for the agent (model-agnostic). PostgreSQL
+ pgvector. SQLModel. rapidfuzz. Faker for synthetic data. OpenSanctions + yente (Docker).
Streamlit then Next.js + Tailwind + shadcn/ui. promptfoo + pandas for eval. Docker Compose.
Deploy to Railway or Render.

---

## 11. Milestones

1. Setup: repo, FastAPI skeleton, Docker Compose (Postgres + yente), OpenSanctions loaded.
2. Data and eval first: synthetic applicants with real false-positive patterns, matching
   layer, labelled eval set.
3. The agent: context assembly, structured output, swappable model; run against the eval.
4. UI and multi-tenancy: queue, case detail, tenant config, audit log.
5. Polish and ship: full Docker, live URL, case study.

Build data and eval before the agent. A weak dataset makes a good agent look trivial, and a
good eval is what separates this from a tutorial.

---

## 12. Open questions

- Which jurisdictions to model as rule packs in v0 (suggest CySEC + FSCA).
- Confidence representation: FP likelihood vs match likelihood (pick one, be consistent).
- How many synthetic applicants and what true-match ratio in the eval set.
- Streamlit only for v0, or straight to Next.js.
