# Constitution

The rules this project does not break. Every agent reads this first, before any
spec, plan, or line of code. Changing it is a deliberate act (see Amendments),
never something that happens mid-task.

## 1. Purpose

A white-label AML screening adjudication copilot for regulated forex/CFD brokers.
For each screening hit it recommends clear or escalate, with a confidence score
and a written, auditable reason. It auto-clears only high-confidence false
positives and routes everything else to a human with the case pre-assembled.
It never auto-clears a genuine sanctions match. See SPEC.md for the full scope.

## 2. Product doctrine

The beliefs every design decision serves. Drawn from how the identity and
screening industry actually operates.

1. The two errors are not equal. A false negative (a real sanctioned entity
   cleared) can mean fines and reputational damage. A false positive is cost and
   friction. Tune conservative. Never auto-clear a genuine match.
2. No black boxes. Every decision carries a written reason and a trail a
   regulator can read a year later. Explainability is part of the product.
3. Humans stay on the hard calls. Automate data gathering and obvious clears.
   Route the ambiguous to a person. Never fully automate a consequential decision.
4. The metric is the product. Precision and recall on a labelled eval set are how
   we judge the agent, with false negatives weighted far heavier.
5. Every tenant is different. Risk appetite, jurisdiction, lists, and thresholds
   live in config, never in code. One codebase, per-tenant variants.
6. Garbage in, garbage out. Decision quality tracks the quality and freshness of
   the list data.
7. Assume an adversary. Names are transliterated, dates nudged, identities
   synthesised. Design for the fraudster, not the tidy user.

## 3. Architecture

Clean architecture, four layers. Dependencies point inward only. An outer layer
may depend on an inner one, never the reverse.

    domain  <-  application  <-  infrastructure  <-  interface

- domain: entities and business rules. Tenant, ScreeningHit, Disposition, and the
  hard sanctions rule. Zero external dependencies. No framework imports, no I/O.
- application: use cases and ports. AdjudicateHit is a use case. The LLM, the
  matcher, and the repositories are ports (interfaces) defined here, not
  implementations.
- infrastructure: adapters that implement the ports. yente matcher, LLM provider,
  Postgres repositories, the simulated vendor payload reader.
- interface: delivery. FastAPI routes and the Next.js UI. Thin. It translates
  HTTP to use-case calls and back.

The dependency rule is the one that matters. If domain imports anything from
infrastructure, the build is wrong.

## 4. SOLID, made concrete

- Single responsibility: one use case does one thing. One adapter talks to one
  external system.
- Open/closed: a new screening vendor or a new LLM is a new adapter behind an
  existing port. No change to domain or application.
- Liskov: any adapter implementing a port is substitutable. Tests run against the
  port, not the concrete.
- Interface segregation: ports are small and specific. A matcher port does not
  carry audit methods.
- Dependency inversion: application depends on ports it owns. Infrastructure
  depends on application by implementing those ports. Wiring happens at the edge
  (composition root), nowhere else.

## 5. Hard AML rules (enforced in code, not left to the model)

- A sanctions topic match on a strong identity match is never auto-cleared,
  whatever the model's confidence. This is a code gate, not a prompt instruction.
- Auto-clear fires only when fp_confidence is above the tenant's
  auto_clear_fp_above threshold and the hit is not a sanctions true-match.
- Everything else routes to the human queue.
- The model's output is advisory. The thresholds and the sanctions gate are the
  authority.

## 6. Audit and privacy

- Every request, record, and audit entry carries tenant_id.
- The audit log is append-only. No updates, no deletes.
- The AI decision is written to the audit log before any analyst sees it, so the
  human review is not anchored by the recommendation.
- No real PII. Synthetic applicants only. Simulated vendor payloads only.
- Secrets come from environment variables. Never commit a key.

## 7. Code and comments

- Comments explain why, especially at layer boundaries and around the hard rules.
  They do not narrate what the code plainly says.
- Public interfaces (ports, use cases, API models) carry docstrings stating intent
  and contract.
- Names say what a thing is. No abbreviations that need a decoder.
- Small functions. A reader should hold one in their head at once.

## 8. Testing and the eval gate

- Every use case has unit tests against mocked ports.
- Every adapter has an integration test against the real dependency where feasible.
- The eval harness runs the labelled hit set and reports precision and recall.
- A false negative in the eval is a hard fail. It blocks the gate. It is never
  downgraded to a warning.

## 9. Git

- main is protected. No direct commits to main.
- One branch per component spec: feat/SPEC-00X-slug.
- Conventional Commits. Scope names the component. Reference the task:
  feat(matching): add rapidfuzz name scorer [SPEC-003/T4].
- One task, one commit. Each commit passes its own tests.
- One pull request per spec. The PR body links the spec, the plan, and the review.
- Feature branch rebases onto main, then merges with --no-ff so each spec is one
  visible unit in history.
- Milestone tags: v0.1-data-eval, v0.2-agent, v0.3-ui-tenancy, v0.4-ship.

## 10. Definition of done

A task is done when: the code satisfies its task and spec, tests pass, the reviewer
agent has passed it against this constitution, the eval gate is green where
relevant, and git-steward has committed it with a conventional message referencing
the task.

## 11. The workflow and its gates

    Constitution -> Specify -> Plan -> Tasks -> Implement -> Review -> Merge

Each arrow is a gate. Nothing crosses until the prior artifact is approved and
committed. Code is always downstream of an approved spec. This is what makes the
work auditable and keeps it from drifting into improvisation.

## 12. Amendments

This document changes only by a deliberate commit of its own, with a reason,
reviewed like any other change. Not mid-task, not silently.
