# Implementation Plan

The project map. It states the architecture requirements, the product decisions,
the data flow, and the whole build broken into phases, specs, tasks, and the exact
commit each task produces.

This plan does not replace the per-spec artifacts. The architect still writes a
`specs/SPEC-00X-*.md` for each slice, the planner still writes `plans/` and
`tasks/`. This is the roadmap those artifacts hang off. Read it with
`.specify/constitution.md` (the rules) and `SPEC.md` (the scope).

---

## 1. How to read this

- Architecture requirements (section 2) are non-negotiable. The reviewer checks
  every task against them.
- Product decisions (section 3) are settled. Reasons and follow-ups are in the
  decision log (section 9).
- The data flow (section 4) is the runtime picture and the layer picture.
- Phases (section 6) run in order. Inside a phase, tasks are one-commit-sized and
  carry the exact Conventional Commit message to use. Parallel-safe tasks are
  marked.

---

## 2. Architecture requirements (non-negotiable)

- R1. Four-layer clean architecture (domain, application, infrastructure,
  interface). Dependencies point inward only. domain imports nothing outward.
- R2. Ports and adapters. The LLM, the matcher, the screening vendor, and the
  repositories are ports defined in application and implemented in infrastructure.
- R3. The sanctions gate is enforced in code. A sanctions topic on a strong
  identity match is never auto-cleared, whatever the model says.
- R4. Thresholds live in tenant config, applied in code. Not in the prompt.
- R5. The audit log is append-only, carries tenant_id on every entry, and records
  the AI decision before any analyst sees it.
- R6. No real PII. Synthetic applicants and simulated vendor payloads only.
- R7. The model is swappable by env/config behind the LLM port. Default Gemini.
- R8. The eval exists before the agent. A false negative is a hard gate failure.
- R9. Multi-tenancy is config-driven. One code path serves every tenant.
- R10. Git: Conventional Commits, one task one commit, one PR per spec, no direct
  commits to main, rebase then merge with --no-ff.

---

## 3. Product decisions

### 3a. Settled

- Stack: Python (FastAPI) engine + Next.js UI. Not MERN. No Express, no MongoDB.
- Confidence representation: fp_confidence, the false-positive likelihood, 0 to 1.
  High means probably noise. Used consistently everywhere.
- Models: Gemini free tier default, Ollama local as zero-cost option, OpenAI or
  Anthropic as the paid comparison arm in the eval. All behind the LLM port.
- Entity store: PostgreSQL with pgvector. Matching through yente in Docker.
- Simulated vendors: ShuftiPro and Sumsub payload shapes.
- UI: Next.js with Tailwind and shadcn/ui. No Streamlit.

### 3b. Decided on 2026-12-31

| # | Decision | Choice for v0 | First needed |
|---|----------|---------------|--------------|
| O1 | Jurisdictions | UAE only | Phase 3 |
| O2 | Eval set | ~300 hits, ~15% true matches, all 8 taxonomy shapes | Phase 1 |
| O3 | UI path | Next.js only, no Streamlit | Phase 4 |
| O4 | Adverse media | Real GDELT feed | Phases 1-2 |
| O5 | Auth and RBAC | Stub only: one fake analyst, tenant picker | Phase 5 |
| O6 | pgvector | Active, for article search and name matching | Phases 1-2 |
| O7 | Entity types | Individuals plus a few synthetic companies | Phase 1 |

Reasons, assumptions and follow-ups are in the decision log (section 9).

---

## 4. Data flow architecture

### Runtime flow (one hit, end to end)

```mermaid
flowchart TD
  V[Simulated vendor payload<br/>ShuftiPro or Sumsub] --> I[FastAPI ingestion<br/>Pydantic validation]
  I --> M[Matching layer<br/>yente candidates + rapidfuzz features]
  M --> G{Sanctions true-match?<br/>code gate}
  G -- yes --> Q[Analyst review queue]
  G -- no --> A[Adjudication agent<br/>PydanticAI, swappable LLM]
  A --> T{fp_confidence above<br/>tenant auto_clear threshold?}
  T -- yes --> C[Auto-clear<br/>reason logged]
  T -- no --> Q
  C --> AU[(Append-only audit log<br/>tenant_id, AI decision logged first)]
  Q --> AU
  Q --> H[Analyst: approve / override / escalate]
  H --> AU
```

The sanctions gate sits before the confidence check on purpose. A true sanctions
match never reaches the auto-clear branch, regardless of model confidence.

### Layers (dependency direction points inward)

```mermaid
flowchart LR
  subgraph interface
    api[FastAPI routes]
    ui[Next.js UI]
  end
  subgraph infrastructure
    yente[yente adapter]
    llm[LLM adapter]
    repo[Postgres repositories]
    vend[vendor payload reader]
  end
  subgraph application
    uc[AdjudicateHit use case]
    ports[[ports: matcher, llm, repos, audit]]
  end
  subgraph domain
    ent[entities + hard rules]
  end
  ui --> api
  api --> uc
  uc --> ports
  uc --> ent
  yente -. implements .-> ports
  llm -. implements .-> ports
  repo -. implements .-> ports
  vend -. implements .-> ports
```

Reading it: interface depends on application, application depends on domain and on
ports it owns, infrastructure depends on application by implementing those ports.
Nothing points from an inner layer to an outer one. Wiring happens once, at the
composition root in interface.

---

## 5. Milestones and tags

Per the constitution. A tag marks a milestone's completion.

- v0.1-data-eval : Phase 1 done.
- v0.2-agent : Phase 2 done.
- v0.3-ui-tenancy : Phases 3 and 4 done.
- v0.4-ship : Phase 5 done.

---

## 6. Phases, specs, tasks, commits

Phase 0 is done. Each later task lists its branch and the exact commit message.
Conventions: scope is the component, the task id is in brackets, one commit per
task, each commit green on its own tests.

### Phase 0: Factory and scaffold (DONE)

- Constitution, 8 agents, 5 commands, kyc-aml-domain skill, layer skeleton, SPEC.
- Commit: `chore: scaffold spec-driven software factory` (2d1fa09).

### Phase 1: Data and eval backbone  (SPEC-001)

Branch: `feat/SPEC-001-data-eval`. Milestone tag at end: `v0.1-data-eval`.
Build this before the agent. A strong eval is what lets the agent prove itself.

- T1 Docker Compose for Postgres (pgvector) and yente.
  `chore(infra): docker-compose for postgres(pgvector) and yente [SPEC-001/T1]`
- T2 OpenSanctions loader into Postgres (start with the sanctions subset).
  `feat(data): opensanctions loader into postgres [SPEC-001/T2]`
- T3 Domain entities: Applicant, ScreeningHit, MatchedEntity (pure domain).  [parallel with T1/T2]
  `feat(domain): core screening entities [SPEC-001/T3]`
- T4 Matcher port + yente adapter (POST /match/default).
  `feat(matching): matcher port and yente adapter [SPEC-001/T4]`
- T5 Match features: rapidfuzz name_score, dob_match, country_match.
  `feat(matching): rapidfuzz match features [SPEC-001/T5]`
- T6 Synthetic applicant generator (Faker) with the false-positive patterns.
  `feat(data): synthetic applicant generator with fp patterns [SPEC-001/T6]`
- T7 Labelled eval set assembled from the taxonomy (gold dispositions).
  `feat(eval): labelled hit set from taxonomy [SPEC-001/T7]`
- T8 Eval harness: precision and recall, false negatives weighted and listed.
  `feat(eval): precision/recall harness with fn gate [SPEC-001/T8]`
- T9 Rules-only baseline adjudicator, to benchmark the agent against later.
  `feat(eval): rules-only baseline adjudicator [SPEC-001/T9]`

### Phase 2: The adjudication agent  (SPEC-002)

Branch: `feat/SPEC-002-agent`. Milestone tag at end: `v0.2-agent`.

- T1 Disposition output contract (Pydantic): recommendation, fp_confidence,
  rationale, sources, hit_type.
  `feat(domain): disposition output contract [SPEC-002/T1]`
- T2 LLM port + Gemini adapter via PydanticAI.
  `feat(agent): llm port and gemini adapter [SPEC-002/T2]`
- T3 Context assembly: applicant, matched entity, features, hit_type, tenant rule
  pack.
  `feat(agent): context assembly [SPEC-002/T3]`
- T4 AdjudicateHit use case in application, thresholds applied in code.
  `feat(application): adjudicate hit use case [SPEC-002/T4]`
- T5 Sanctions true-match gate enforced and tested (hard rule).
  `feat(application): sanctions true-match gate [SPEC-002/T5]`
- T6 Ollama adapter (swappable, zero cost).
  `feat(agent): ollama adapter [SPEC-002/T6]`
- T7 Run agent against the eval, compare to the baseline, record the numbers.
  `test(eval): agent vs baseline precision/recall [SPEC-002/T7]`

### Phase 3: API, persistence, multi-tenancy  (SPEC-003)

Branch: `feat/SPEC-003-api-tenancy`. (Milestone tag deferred to end of Phase 4.)

- T1 SQLModel schema + migrations: tenant, applicant, screening_hit, disposition,
  audit_log. tenant_id on every table.
  `feat(infra): sqlmodel schema and migrations [SPEC-003/T1]`
- T2 Postgres repositories behind the repo ports.
  `feat(infra): postgres repositories [SPEC-003/T2]`
- T3 Append-only audit log adapter, AI decision written first.
  `feat(infra): append-only audit log [SPEC-003/T3]`
- T4 Tenant config loader (tenants.yaml) and the UAE rule pack.
  `feat(tenants): config loader and uae rule pack [SPEC-003/T4]`
- T5 FastAPI ingestion endpoint, Pydantic validation, ShuftiPro/Sumsub shapes.
  `feat(interface): ingestion endpoint [SPEC-003/T5]`
- T6 Queue and decision endpoints: approve, override (reason required), escalate.
  `feat(interface): queue and decision endpoints [SPEC-003/T6]`
- T7 Composition root: wire adapters to ports, one place.
  `feat(interface): composition root wiring [SPEC-003/T7]`
- T8 End-to-end integration tests: ingest, adjudicate, audit.
  `test(interface): end to end pipeline tests [SPEC-003/T8]`

### Phase 4: Analyst UI  (SPEC-004)

Branch: `feat/SPEC-004-ui`. Milestone tag at end: `v0.3-ui-tenancy`.

- T1 Next.js scaffold, Tailwind, shadcn/ui, tenant theming from config.
  `feat(web): next.js scaffold with tenant theming [SPEC-004/T1]`
- T2 Review queue screen (columns, filters, sort).
  `feat(web): review queue [SPEC-004/T2]`
- T3 Case detail: applicant vs entity, features, AI panel with rationale, sources,
  model used, and the actions.
  `feat(web): case detail [SPEC-004/T3]`
- T4 Tenant admin screen (branding, lists, thresholds, vendor).
  `feat(web): tenant admin [SPEC-004/T4]`
- T5 Wire decisions to the API, override reason enforced client side too.
  `feat(web): wire decisions to api [SPEC-004/T5]`

### Phase 5: Polish and ship  (SPEC-005)

Branch: `feat/SPEC-005-ship`. Milestone tag at end: `v0.4-ship`.

- T1 Full Docker Compose: engine, web, postgres, yente.
  `chore(infra): full compose stack [SPEC-005/T1]`
- T2 Auth stub and minimal RBAC stub.
  `feat(interface): auth stub [SPEC-005/T2]`
- T3 Ops dashboard: hit volume, auto-clear rate, escalation rate, eval metrics.
  `feat(web): ops dashboard [SPEC-005/T3]`
- T4 Deploy to Railway or Render, live URL.
  `chore(deploy): railway deploy [SPEC-005/T4]`
- T5 Case study and architecture write-up.
  `docs: case study and architecture writeup [SPEC-005/T5]`

---

## 7. Definition of done, per phase

A phase is done when every task in it is committed with its stated message, the
reviewer has passed each against the constitution, the relevant tests and (from
Phase 1 on) the eval gate are green with zero false negatives, the spec's PR is
merged with --no-ff, the milestone tag is set, and the LEARNING.md entries for the
phase are written.

---

## 8. Risks to watch

- OpenSanctions bulk size. Start with the sanctions subset, not the full default
  collection, or local Postgres load will be slow.
- yente setup friction in Docker. Budget time for T1 of Phase 1.
- Free-tier LLM rate limits during eval runs. Cache results; keep the eval set
  modest (see O2).
- Eval honesty. The temptation is to tune until the number looks good. The
  false-negative gate and the fixed labelled set guard against that.

---

## 9. Decision log

### 2026-12-31: O1 to O7

Decided by Noman. These replace the earlier assumed defaults.

| # | Choice | Replaces | Gains | Gives up |
|---|--------|----------|-------|----------|
| O1 | UAE only | CySEC + FSCA | Focus on the MENA market | Proof of several regulators in v0 |
| O2 | ~300 hits, ~15% true matches | Was open | ~45 true matches to measure recall | Production-like skew |
| O3 | Next.js only | No change | No throwaway UI | An early visual demo |
| O4 | Real GDELT feed | Synthetic only | Adverse media on real news | A smaller v0 |
| O5 | Stub only | No change | Time for the AML logic | Real login and roles |
| O6 | pgvector for articles and names | Installed but idle | Search by meaning | A simpler matching layer |
| O7 | Individuals plus a few synthetic companies | No change | Catches a clean company with a sanctioned owner | Real registry data |

### Working assumptions (proposed, confirm in the specs)

- Both example tenants are UAE brokers. v0 shows multi-tenancy through branding,
  thresholds and lists, not through different regulators.
- The eval uses a saved snapshot of articles, because live news changes results.
- Name vectors only add candidate matches. They never clear a hit, and they stay
  only if they beat rapidfuzz + yente on the eval.
- Code, not the LLM, screens every known owner of a company.
- About 15 to 20 of the ~300 eval hits are company cases.

### Follow-ups (before the affected specs are approved)

- Add tasks to section 6 for the GDELT adapter, article fetching, embeddings and
  vector search, and add them to the section 4 diagrams. Phases 1 and 2 grow.
- GDELT articles name real people. Check this against R6 and
  constitution section 6 (no real PII).
- Define "true match" before SPEC-001/T7. The taxonomy labels most shapes escalate,
  including common-name collisions, so escalate and true match are not the same.
- Check the UAE PEP rules against Cabinet Resolution 134 of 2025.
- Choose the UAE regulator to model: mainland CMA or a free zone (DFSA, ADGM).
