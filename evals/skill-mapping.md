# Skill mapping and review quality eval

Use this to compare a delivery skill (`casa-explore`, `casa-review`) against a baseline on a real
task: the same task mapped by hand, a previous wording of the skill, or no skill. It runs outside
CI and complements the decision eval for delivery-skill handoffs.

## Setup

- Start each run in a fresh session with no access to the other run's conversation.
- Use a clean checkout of the default branch at a recorded commit. It must not contain the
  proposal being compared.
- Give each run only the original request, never hints about what is wrong or about the expected
  solution.
- Keep the model, effort, permissions and time budget identical across runs.

## Register the criteria before reading any result

Write down, before the first run returns:

1. what the baseline read and what it deliberately did not open;
2. the criteria you will score, for example: found the Spec that already governs the behavior;
   found the upstream decisions that constrain the change; code facts with `path:line`, and
   whether they came from reading or from running; constraints such as data deletion, tests that
   lock the contract and human callers; the ADR / Spec / code-only conclusion; owner questions
   made explicit;
3. who judges. Prefer independent reviewers (`casa-review` in a fresh context) over the author of
   either run.

## Execution log

Ask each skill run to keep a short log next to its answer:

- what each step of the skill led it to open;
- where the skill text was ambiguous or too short;
- what it did **beyond the skill**, and why.

Findings marked "beyond the skill" are the main input for improving the skill's wording.

## Report

Score both answers against the registered criteria. Report the commit, model, number of tool calls
and wall time for each run, and the reviewers' blocker and concern counts. Keep the comparison
claim to the task that was run. A single task does not measure delivery time or escaped defects.
