---
status: proposed
date: 2026-11-29
builds-on: [ADR-0017, ADR-0020]
superseded-by: null
deciders: [maicon]
---

# Delivery skills map from a pinned base, surface owner decisions, and get an independent review before acceptance

## Context and Problem

In one T1 adopter, an agent proposed an ADR and a Spec after mapping the context by hand. To compare, `casa-explore` was then run in a fresh session on a clean checkout with only the original request. Two reviewers with no access to the authoring conversation then checked the proposal against the code (issue #47):

1. **The explore skill under-specifies the mapping.** The isolated `casa-explore` produced a better map on every criterion recorded beforehand. About a third of its best findings were marked by the agent itself as "beyond the skill". Step 3 picks ADRs and Specs by title only, so it missed the Spec that already governed the behavior. Climbing `builds-on` has no stopping rule. Step 4 is one line and names none of the impact areas the agent found useful: callers, human-facing screens that use the same code, data deletion, tests that lock the contract, and infrastructure. Running the current behavior found three real defects that reading had missed. The brief asks for neither code facts with file and line nor a baseline. The generated index is too large to read whole.
2. **Owner decisions were embedded in technical text.** The reviewers found ten product or business choices written into the proposal as if they were technical. The isolated explore returned six explicit questions instead. §5.1 forbids inventing business decisions, but no step of `casa-propose` makes the author list them.
3. **The author reviewed their own proposal.** The context-free reviewers found 2 blockers and 23 concerns in a proposal that passed `docs-check`. Among them were a hidden regression, other human callers of the same code, and a wrong claim about data deletion. Nothing in the cycle asks for this review before the human accepts.
4. **The mapping ran on a stale base.** The checkout was nine commits behind the default branch. Part of the analysis was wrong because of it: a feature that had already shipped was reported as missing.
5. **Status drift is silent.** A Spec can be `accepted` or `implemented` while an ADR it builds on is still `proposed`. The #45 audit counted 16 such cases, and SPEC-0013 left this as a follow-up.

## Decision Drivers

- Agent review stays assistive, never a gate (ADR-0017).
- Wording where judgment is needed, and a warning where the check is mechanical and cheap.
- No adopter fails after upgrading.

## Considered Options
<!-- Always list the smallest change that solves the observed problem (or doing nothing),
     even when it is not the option chosen (ADR-0020). -->

### Option 1 — Wording in `casa-explore` and `casa-propose` only

Add the pinned base, content search, impact checklist and owner decisions to the two skills. Mention an independent review in one line.

**Pros:** smallest change; no new skill.
**Cons:** "get an independent review" with no procedure is what the authoring agent already skipped. It also gives the reviewer no lenses, severity scale or verdict to report.

### Option 2 — Wording, a new assistive `casa-review` skill, and one warning

Option 1, plus a portable skill that a fresh agent runs on a proposal before acceptance, plus a `docs-check` warning for a Spec accepted over a proposed ADR.

**Pros:** the review has a written procedure that any host can run in a fresh context. Status drift appears at the gate without failing anyone.
**Cons:** one more skill to distribute and translate. Adopters with drift see new warnings.

### Option 3 — Make the review a gate

Require a review report file before a Spec leaves `draft`.

**Pros:** cannot be skipped.
**Cons:** contradicts ADR-0017. An agent verdict cannot be checked mechanically, and the gate would measure that a file exists, not the review.

## Decision

Adopt option 2.

1. `casa-explore` pins the base before mapping. It searches ADRs and Specs by content as well as by title, stops climbing `builds-on` at accepted decisions that already constrain the task, and walks an impact checklist. It runs the current behavior when that is cheap, and its brief carries code facts with file and line, a baseline, and the owner's questions.
2. `casa-propose` lists every product or business choice the proposal depends on as an owner decision, under `## Open questions` in a Spec or `docs/BACKLOG.md` in a trackerless repository. It asks for an independent review before requesting acceptance.
3. A new assistive skill, `casa-review`, distributed with the other `casa-*` skills, reviews a proposal in a fresh context against the code at a pinned base. It applies four lenses: facts, feasibility, collateral impact and document readiness. It reports findings with evidence and severity and a verdict that never says "approved". On request, it adds a plain-language summary for a non-technical approver.
4. `docs-check` warns when an `accepted` or `implemented` Spec builds on a local ADR whose status is `proposed`.

## Consequences

- Proposals arrive at human review with their owner decisions listed and a review report attached. Accepting them stays a human act on the PR.
- The cycle documents six skills. The site, `casa-init` and the tests change their counts.
- A host without subagents can still run `casa-review` in a new session. The report then says whether the review was independent.
- The review is proportional. An ADR, several documents together, or a Spec that changes a public contract get a fresh-context review. A single small Spec may be reviewed in the authoring session, and the report says it was not independent.
- Adopters with Specs accepted over proposed ADRs see one warning per case, and nothing fails.
- Whether a Spec describes behavior that is already in the code stays a judgment in the explore checklist. It is not validated.

## Confirmation

```bash
bash scripts/test-docs-check     # SPEC-0014 cases 1–3
scripts/test-casa-init           # SPEC-0014 cases 4–6
scripts/test-site                # SPEC-0014 case 7
python3 scripts/docs-check       # this repository stays green under the new warning
```
