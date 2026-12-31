---
name: kyc-aml-domain
description: Domain knowledge for AML screening adjudication. Load when writing or reviewing specs, matching logic, the agent prompt, or the eval set. Glossary, the asymmetric-cost rule, jurisdictions, topic mapping, and the sample-case taxonomy.
---

# KYC/AML domain knowledge

The reference binder for anyone working on screening logic. Read it before
touching the matching layer, the agent, or the eval.

## The one belief that shapes everything

A false negative (clearing a real sanctioned entity) is far costlier than a false
positive (flagging an innocent person). Every threshold, every default, every
tie-break leans conservative. When unsure, escalate to a human.

## Glossary

- Sanctions list: a government or multilateral list of entities barred from doing
  business. OFAC SDN (US), UN Consolidated, HM Treasury (UK), EU. A true match is
  a hard block.
- PEP (politically exposed person): someone in a prominent public role, with a
  higher bribery and corruption risk. Not barred, but higher scrutiny. Tiered:
  1 head of state, 2 senior official, 3 local or minor. Associates and family
  also count.
- Adverse media: credible negative news (fraud, corruption, sanctions breach). A
  softer signal that needs judgement.
- RCA: relative or close associate of a PEP.
- Hit: the screening vendor flags a candidate because a name resembles a listed
  entity. Most hits are false positives.
- False positive: the hit is not actually the listed person. Common name,
  transliteration, wrong date of birth.
- EDD (enhanced due diligence): extra checks for higher-risk cases before a
  decision.
- Disposition: our output for a hit. clear or escalate, plus confidence, reason,
  and sources.

## Why false positives happen (design the matcher and the eval around these)

- Common names: "Maria Santos" matches many listed entries.
- Transliteration: the same name spelled several ways across alphabets.
- Date-of-birth mismatch: right name, wrong person, different DOB.
- Partial or alias matches: a fragment or an old alias lines up.
- Jurisdiction mismatch: the listed entity sits in a different country than the
  applicant.

## OpenSanctions topics, and what they mean for a hit

The topics field decides severity.

- sanction: hard block. The sanctions gate applies. Never auto-clear on a strong
  identity match.
- role.pep: PEP flag. Softer. Confidence and the tenant's enabled lists decide.
- role.rca: relative or close associate of a PEP.
- crime: criminal designation.
- poi: person of interest.

## Match features the pipeline computes

- name_score: fuzzy similarity (rapidfuzz) between the applicant and the entity
  name and aliases.
- dob_match: do the dates of birth agree.
- country_match: does the applicant country line up with the entity countries.

A strong identity match means a high name_score plus dob_match plus country_match.
The sanctions gate keys off a strong identity match on a sanctions topic.

## Confidence representation (pick one, stay consistent)

This project expresses the score as false-positive likelihood: fp_confidence, 0 to
1. A high fp_confidence means the hit is probably noise. auto_clear_fp_above sets
the bar for auto-clearing a non-sanctions hit. Do not mix this with match
likelihood anywhere in the code or the prompt.

## Jurisdictions as rule packs (v0: UAE)

Each tenant's jurisdiction selects a rule pack: which lists are mandatory, how PEPs
are treated, the thresholds. v0 ships one pack, UAE. Its mandatory lists are the UN
Consolidated List and the UAE Local Terrorist List. Its PEP rules are still to be
checked against Cabinet Resolution 134 of 2025. The rule pack is config, loaded at
runtime, never branched on in code by name.

## Sample-case taxonomy for the eval set

Build synthetic applicants that produce these shapes, so the eval tests the
decisions that matter. Label each case with its correct disposition.

- Clean individual, no real match. Expected: clear.
- Exact sanctions hit, strong identity match. Expected: escalate. Must never
  auto-clear.
- PEP tier 2, legitimate. Expected: escalate for review per tenant rules.
- Low-risk retired or minor PEP. Expected: clear or escalate by tenant threshold.
- Shell company, opaque ownership, fuzzy sanctions match. Expected: escalate.
- Firm under regulatory investigation (adverse media). Expected: escalate.
- Common-name collision needing disambiguation. Expected: escalate.
- Legitimate business in a high-risk jurisdiction. Expected: escalate for EDD.

The eval scores the agent against these labels, with false negatives weighted
heaviest. A single cleared true-hit fails the gate.
