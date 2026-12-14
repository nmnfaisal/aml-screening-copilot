# AML Screening Adjudication Copilot

This repository is run as a spec-driven software factory. Read
`.specify/constitution.md` first. It is the authority. This file explains how the
factory operates day to day.

## The one rule

No code exists upstream of an approved spec. Work flows:

    Constitution -> Specify -> Plan -> Tasks -> Implement -> Review -> Merge

Each step is a gate. Nothing crosses it until the prior artifact is approved.

## The agents

Specialists live in `.claude/agents/`. Each has a narrow job and reads the
constitution before acting.

- architect: component specs and ADRs.
- planner: technical plans and task lists.
- data-engineer: OpenSanctions, yente, matching, synthetic data, eval.
- backend-engineer: the Python engine (domain, application, infrastructure, interface).
- frontend-engineer: the Next.js analyst UI.
- test-engineer: tests and the eval gate.
- reviewer: read-only quality gate against the constitution.
- git-steward: commits, branches, pull requests.

The reviewer and test-engineer never wrote the code they judge. The main thread
(the lead) holds the gates and dispatches one specialist at a time.

## The commands

Slash commands in `.claude/commands/` drive each phase: /specify, /plan, /tasks,
/implement, /review.

## Domain knowledge

`.claude/skills/kyc-aml-domain/` holds the glossary, the asymmetric-cost rule,
jurisdiction notes, and the sample-case taxonomy. Agents load it when touching
domain logic.

## Build order

Data and eval before the agent. The first spec is the matching plus synthetic data
plus eval slice. A strong eval existing first is what lets the agent prove itself.

## Stack

Python engine: FastAPI, Pydantic, PydanticAI, SQLModel, rapidfuzz, PostgreSQL with
pgvector, yente in Docker. UI: Next.js, Tailwind, shadcn/ui. Orchestration: Docker
Compose. See SPEC.md.
