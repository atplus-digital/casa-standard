---
status: implemented
date: 2026-11-29
builds-on: [ADR-0021]
implemented-by:
  - scripts/docs-check
  - scripts/test-docs-check
  - scripts/casa-init
  - scripts/test-casa-init
  - scripts/build-site
  - scripts/test-site
  - docs/templates/skills/casa-explore/SKILL.md
  - docs/templates/skills/casa-propose/SKILL.md
  - docs/templates/skills/casa-review/SKILL.md
---

# casa-explore and casa-propose evidence prompts, casa-review skill, and proposed-ADR warning

## Goal

An agent that maps a task starts from the current default branch. It finds the decisions that govern the task by content and returns code facts, a baseline and the owner's questions. The author of a proposal lists the owner decisions and gets a context-free review before asking for acceptance. The gate warns when a Spec is accepted over an ADR that nobody accepted.

## Flow

1. `casa-explore` fetches and records the base, maps the context with the expanded steps, and returns the brief.
2. `casa-propose` writes the documents, lists owner decisions, and asks for `casa-review` in a fresh context.
3. `casa-review` pins the base, checks the proposal through four lenses, and returns findings and a verdict. The human accepts or asks for changes on the PR.
4. `docs-check` compares each accepted or implemented Spec with the status of the local ADRs in its `builds-on`.
5. `casa-init` distributes the six skills, as it already does for the five.

## Contract

- **Proposed-ADR warning.** For every Spec with status `accepted` or `implemented`, and every local `builds-on` entry that is an ADR with status `proposed`: `SPEC-NNNN: <status> but builds on ADR-NNNN, still proposed — accept the ADR or move the Spec back to draft (ADR-0021)`. Cross-repo references are skipped. Exit code is unchanged.
- **`casa-explore`.** It records the base commit before mapping. Step 3 also searches document bodies for the names the task touches, such as a tool, table, route or screen, and it stops climbing `builds-on` at accepted decisions that already constrain the task. Step 4 lists the impact checklist: callers, human-facing screens, data deletion and retention, tests that lock the contract, and infrastructure. It also tells the agent to run the current behavior when that is cheap. The brief adds code facts with file and line, a baseline or "not measured", and explicit questions for the owner. It suggests filtering `docs/index.json` instead of reading it whole.
- **`casa-propose`.** It has a step that lists every product or business choice the proposal depends on as an owner decision, under `## Open questions` or in `docs/BACKLOG.md`, never decided inside the text. Before acceptance is requested, it points to `casa-review` in a fresh context.
- **`casa-review`.** It is assistive and never a gate. It pins the base and records the base commit and the documents read. It runs four lenses: facts, feasibility, collateral impact and document readiness. Each finding records the claim, the evidence, a severity (`blocker`, `concern` or `note`) and an action. The verdict is one of: not ready, ready with concerns, ready for the human decision. It says whether the review was independent. A plain-language summary for a non-technical approver is optional.
- **Distribution.** `casa-init` copies `casa-review` to both skill directories. The site lists six skills in cycle order, with `casa-review` between `casa-propose` and `casa-apply`. `site/i18n/pt/skills.json` carries its translation.

## Edge cases

| # | WHEN ⟨trigger⟩ | THE SYSTEM SHALL ⟨response⟩ |
|---|---|---|
| 1 | WHEN an `accepted` Spec builds on a local ADR with status `proposed` | THE SYSTEM SHALL emit the proposed-ADR warning naming both documents and exit 0 |
| 2 | WHEN a `draft` Spec builds on a `proposed` ADR | THE SYSTEM SHALL emit no proposed-ADR warning |
| 3 | WHEN an `accepted` Spec builds on an `accepted` ADR | THE SYSTEM SHALL emit no proposed-ADR warning |
| 4 | WHEN `casa-init` installs the skills in a T1 target | THE SYSTEM SHALL deliver `casa-review` in `.agents/skills` and `.claude/skills`, identical to the rendered template |
| 5 | WHEN `casa-init` installs `casa-explore` | THE SYSTEM SHALL deliver a skill that pins the base, searches by content, lists the impact checklist, and asks for file-and-line facts, a baseline and owner questions |
| 6 | WHEN `casa-init` installs `casa-propose` | THE SYSTEM SHALL deliver a skill that lists owner decisions and points to `casa-review` before acceptance |
| 7 | WHEN the site is built | THE SYSTEM SHALL list six skills in both languages, with `casa-review` translated in PT-BR |

## Out of scope

- Detecting mechanically that an accepted Spec already describes code that exists: it stays a judgment in the explore checklist (ADR-0021).
- Any gate based on a review report (ADR-0017).
- The HTML decision page of the adopter's local skill this one draws from: the standard keeps a Markdown summary only.

## Open questions

None.

## Definition of Done

```bash
bash scripts/test-docs-check     # exit 0 — cases 1–3 (SPEC-0014/1 to SPEC-0014/3)
scripts/test-casa-init           # exit 0 — cases 4–6 (SPEC-0014/4 to SPEC-0014/6) and SPEC-0010 with six skills
scripts/test-site                # exit 0 — case 7 (SPEC-0014/7) and EN/PT parity
python3 scripts/docs-check       # exit 0 — this repository under the new warning
```

## Human review

- The wording of the new steps in `casa-explore`, `casa-propose` and `casa-review`.
- Whether `casa-review` belongs between `casa-propose` and `casa-apply` in the cycle order.

## Verification

```text
2026-11-29 · bash scripts/test-docs-check → 63 PASS / 0 FAIL (cases 1–3: SPEC-0014/1 to SPEC-0014/3), exit 0
2026-11-29 · scripts/test-casa-init → 80 PASS / 0 FAIL (cases 4–6: SPEC-0014/4 to SPEC-0014/6; SPEC-0010 with six skills), exit 0
2026-11-29 · scripts/test-site → 19 passed, 0 failed (case 7: SPEC-0014/7; EN/PT parity), exit 0
2026-11-29 · python3 scripts/docs-check → 34 docs · 0 error(s) · 0 warning(s), exit 0
Runtime: macOS, Python 3.12, BSD sed behind a GNU-style `sed -i` adapter; the full suite also runs in CI on Linux (docs-check workflow).
```
