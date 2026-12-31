# Learning Log

The running record of what we built, why, and what we saw. One entry per task,
written at the review gate before git-steward commits, while it is fresh. This is
where the project turns from code into understanding, which is the point of
building it as an FDE portfolio piece and not just shipping it.

## How to use this

- One entry per task, under its phase. Keep it short and honest. Numbers and
  surprises matter more than prose.
- Write it at the Review gate, before the commit. git-steward's task is not done
  until the entry exists.
- The "FDE takeaway" line is the transferable lesson: how a product or
  architecture lead at a screening vendor (Sumsub, LexisNexis, Trulioo) would
  frame the same decision. That is the muscle this project is training.

## Entry template

```
### [SPEC-00X/Tn] <title>   (<commit hash or message>)
- Context: why this task, what it depends on.
- What we did: the change, the key files, the layer.
- Decisions: the choices made and why. Alternatives rejected.
- Observed: what happened. Test and eval numbers. Anything surprising.
- Gotchas: traps to remember next time.
- FDE takeaway: the transferable lesson.
```

---

## Phase 0: Factory and scaffold

### [Phase 0] Spec-driven software factory   (chore: scaffold spec-driven software factory, 2d1fa09)
- Context: the goal was a buildable AML adjudication copilot that is explicitly not
  vibe-coded. Clean architecture, SOLID, human-readable, real git history, driven
  by spec-driven development and a set of specialist agents.
- What we did: wrote the constitution (.specify/), eight agent definitions and five
  phase commands (.claude/), the kyc-aml-domain knowledge skill, the four-layer
  engine skeleton plus web/data/eval, and SPEC.md. One clean first commit, 32 files.
- Decisions:
  - Python (FastAPI) + Next.js, chosen over a MERN option. The matching and agent
    core is Python-native (yente, PydanticAI, rapidfuzz, pgvector); bolting Express
    and MongoDB in front would have added a service hop and a second datastore for
    no gain, and read as resume-padding to an FDE interviewer.
  - Confidence is expressed as fp_confidence (false-positive likelihood), picked
    once to avoid mixing it with match likelihood anywhere.
  - The LLM, the matcher, and the vendor are ports with adapters. This is what
    makes the model swappable and the vendor simulated, straight from clean
    architecture rather than as an afterthought.
  - Did not build 13 company "personas." Distilled the shared industry playbook
    into the constitution's product doctrine and the domain skill instead.
  - reviewer and test-engineer are always fresh agents, so code never grades
    itself. Git: one task one commit, PR per spec, rebase then merge --no-ff.
- Observed: git on the connected folder left .lock files it could not remove,
  because file deletion was disabled there. Enabling deletion for the folder let
  git clean its own locks and the first commit came out clean.
- Gotchas: on a connected device folder, git needs delete permission or it leaves
  stale .lock files that break the next command.
- FDE takeaway: the on-disk artifacts (specs, plans, tasks) are the message bus
  between isolated agents. Forcing every handoff to be a written contract is the
  same discipline the dependency rule enforces in the code. Contracts first, both
  for the humans/agents and for the modules.

---

## Phase 1: Data and eval backbone

(entries added per task as the phase runs)

## Phase 2: The adjudication agent

(entries added per task as the phase runs)

## Phase 3: API, persistence, multi-tenancy

(entries added per task as the phase runs)

## Phase 4: Analyst UI

(entries added per task as the phase runs)

## Phase 5: Polish and ship

(entries added per task as the phase runs)
