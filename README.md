# AML Screening Adjudication Copilot

A white-label copilot that adjudicates AML screening hits for regulated forex/CFD
brokers. For each hit it recommends clear or escalate, with a confidence score and
a written, auditable reason. It auto-clears only high-confidence false positives
and routes everything else to a human. It never auto-clears a genuine sanctions
match.

See `SPEC.md` for the full scope, `docs/IMPLEMENTATION_PLAN.md` for the roadmap and
decision log, and `docs/GLOSSARY.md` for the AML and AI terms.

## How this repo is built: a spec-driven software factory

Code is never written ahead of an approved spec. Work moves through gates:

    Constitution -> Specify -> Plan -> Tasks -> Implement -> Review -> Merge

- `.specify/constitution.md` holds the rules. It is the authority.
- `.claude/agents/` holds the specialist agents that do the work.
- `.claude/commands/` holds the slash commands that drive each gate.
- `.claude/skills/kyc-aml-domain/` holds the domain knowledge.
- `specs/`, `plans/`, `tasks/` hold the versioned artifacts. The git history shows
  each spec landing before the code that satisfies it.

## Agents

architect, planner, data-engineer, backend-engineer, frontend-engineer,
test-engineer, reviewer, git-steward. The reviewer and test-engineer never wrote
the code they judge.

## Build order

Data and eval first, then the agent, then the UI and multi-tenancy, then ship. A
strong eval existing before the agent is what lets the agent prove itself.

## Stack

Python engine: FastAPI, Pydantic, PydanticAI, SQLModel, rapidfuzz, PostgreSQL with
pgvector, yente in Docker. UI: Next.js, Tailwind, shadcn/ui. Orchestration: Docker
Compose.

## Status

v0. Factory scaffolded. First spec next: the matching plus synthetic data plus eval
slice.
