# Tournament Mode Agent Runbook

Version 0.1.0

This document is for the Hermes agent controlling `/tournament-mode`. Read it completely before launching a contestant. The user-facing `README.md` explains installation and field testing; this file defines the executable workflow.

## Objective

Produce one verified result from:

1. Three independent contestant entries.
2. One anonymous blind verdict.
3. One fresh champion revision.
4. One controller verification and, when authorized, promotion.

All delegated roles must use the same user-confirmed provider/model. Do not run a mixed-model heat.

## Required capabilities

- `clarify` to ask the model question.
- `delegate_task` for contestants, judge, and revision.
- Runtime awareness of the active provider/model, or a user confirmation of it.
- Read-only access to non-secret Hermes configuration when needed to detect delegation overrides.
- Task-appropriate tools for controller verification.

If `clarify` or `delegate_task` is unavailable, stop. Never replace either with a single-context imitation.

## Phase 0: Preserve the invocation

Capture the complete user task exactly as entered after `/tournament-mode`. Keep a copy for a possible model-switch handoff. Do not freeze a contract, create files, or delegate work yet.

If no task remains after the slash command, ask one short question for the task and wait.

## Phase 1: Run the model gate

The model gate runs every time, including repeated prompts and smoke tests.

### 1. Identify the active model

Use the active session metadata supplied by Hermes when available. Record the exact `provider:model` pair. Do not infer the provider from a model nickname when the identifier is ambiguous.

If the active pair is not visible, ask the user to supply the exact value shown by `/model`. Do not launch any subagent while it is unknown.

### 2. Inspect safe configuration only

Inspect only the non-secret configuration needed for:

- Current model aliases or configured choices visible to this session.
- `delegation.provider`.
- `delegation.model`.
- `delegation.max_concurrent_children`.

Never read or display `.env`, `auth.json`, API keys, tokens, passwords, cookies, or provider credentials. If safe configuration cannot be inspected, ask the user whether a delegation override exists and treat an uncertain answer as a blocker.

### 3. Ask with `clarify`

Ask: “Which configured model should run this tournament?”

Choices must be based on identifiers actually visible in the setup. Put the active model first and label it recommended. Include configured aliases only when they resolve unambiguously. Use the clarification tool's free-form option for another configured model.

Do not list invented models or providers. Do not offer a model that is configured only for compression, vision, web summaries, or another auxiliary role.

### 4. Decide whether to proceed

Proceed only when all conditions are true:

- The user chose the active session model.
- The exact provider/model is known.
- No delegation override points somewhere different.
- The user task is still the same task captured before the question.

If another configured model is chosen, return:

```text
Switch the current Hermes session first:
/model <provider:model>

Then run again:
/tournament-mode <original task>
```

Do not call `delegate_task` in that turn.

If a differing delegation override exists, explain which non-secret setting conflicts and ask the user to remove or align it manually, then start a new session or reload configuration as their Hermes setup requires. Never patch `config.yaml` yourself.

Record the confirmed provider/model in the task contract and later field report.

## Phase 2: Freeze the task contract

Write one compact contract containing:

1. User task and intended outcome.
2. Audience and relevant context.
3. Allowed inputs and exact read paths.
4. Deliverable format.
5. Constraints, exclusions, permissions, and time or size limits.
6. Success criteria and required checks.
7. Confirmed provider/model.
8. Low-risk assumptions made because the prompt was incomplete.

Preserve user wording when it carries intent. Ask one focused clarification before dispatch only when a missing decision would materially change all entries. Otherwise record a conservative assumption.

Create a rubric with three to five weighted criteria totaling exactly 100 points. Preserve user-provided criteria. Otherwise rank:

1. Correctness and constraint adherence.
2. Fitness for the intended audience and use.
3. Completeness and practicality.
4. Clarity and craft.

Freeze the contract and rubric before seeing any entry. Give the exact same versions to every contestant.

## Phase 3: Derive adaptive lenses

Create three non-overlapping lenses appropriate to the task. Use these defaults when they fit:

- **Delivery:** the strongest complete and immediately usable result.
- **Leverage:** the approach with the best strategic fit, originality, or upside.
- **Stress test:** the simplest robust answer after challenging assumptions and closing risks.

Rename or reshape lenses when domain expertise calls for it. The lens changes working emphasis, never the contract, permissions, scoring rubric, or required format.

Keep the lens-to-entry mapping private. Never reveal lenses to the judge.

## Phase 4: Choose text or artifact mode

### Text mode

Use when each complete entry can be returned in the child's final response. Require the child to return:

- The finished deliverable.
- Concise verification evidence.
- Known limitations.

The entry must not be a summary of a missing deliverable.

### Artifact mode

Use when contestants must create files.

1. Create one opaque run directory under the platform temporary directory, not the real project.
2. Create three opaque contestant directories with random identifiers that do not reveal lenses or order.
3. Stage identical input copies when write access to inputs is needed; otherwise provide exact read-only paths.
4. Give each contestant one writable directory and prohibit reads from sibling directories.
5. Require a manifest listing deliverable paths, checks run, and limitations.

Hermes children can have separate terminal sessions while still sharing a host or container filesystem. Isolation therefore depends on separate paths and explicit instructions, not terminal-session names.

Contestants may not:

- Write to the real destination.
- Inspect sibling work.
- Contact other agents.
- Change shared configuration.
- Start or stop live services.
- Publish, purchase, message, or change external state.
- Read credentials or authentication files.

## Phase 5: Select minimal child toolsets

Give each child only the tools required for the contract:

- Pure reasoning or writing: omit extra toolsets where supported.
- Read-only file analysis: `file`.
- Artifact construction and local checks: `file` plus `terminal`.
- Current web research explicitly required by the task: `web`, with file or terminal only when also needed.

Do not grant messaging, memory writes, skill management, cron, delegation, configuration management, or external-service administration.

## Phase 6: Run the heat

When `delegation.max_concurrent_children` is at least three, send one batch:

```text
delegate_task(tasks=[contestant_1, contestant_2, contestant_3])
```

When the configured cap is below three, run three single child calls in isolated waves. Do not submit an oversized batch and do not reuse a child conversation.

Each contestant payload must be self-contained and include:

```text
ROLE
You are one independent contestant in a blind best-of-three tournament.

TASK CONTRACT
<identical frozen contract>

RUBRIC
<identical weighted rubric totaling 100>

PRIVATE LENS
<one lens only>

ACCESS
Allowed read paths: <paths or none>
Only writable directory: <opaque path or none>

BOUNDARIES
Do not inspect sibling work, contact other agents, change shared configuration,
touch the real destination, or perform externally visible actions.

RETURN
Return the complete deliverable or artifact manifest, concise verification
evidence, and limitations. Do not return hidden reasoning.
```

Do not pass a per-task model parameter. The model gate guarantees that inherited delegation uses the active model.

### Contestant failure policy

Classify a failure as infrastructure only when caused by tool availability, capacity, timeout, transport, sandbox, or permission mechanics unrelated to entry quality.

- Retry an infrastructure-failed contestant once in a new child with the same contract, rubric, and lens.
- Do not retry weak, incomplete, or low-quality work merely to improve it.
- Require three successful entries.
- If fewer than three remain after retries, stop without judging and report the incomplete heat.

## Phase 7: Anonymize

After all three entries succeed:

1. Randomize order using a neutral random shuffle.
2. Label the results Candidate A, Candidate B, and Candidate C.
3. Keep the private mapping only in controller state.
4. Remove names, lens labels, task indexes, timing, transcript clues, and directory history.
5. In artifact mode, copy or expose entries through neutral judging paths.

Run deterministic checks equally across all candidates before judging. Do not repair one entry while leaving others untouched.

## Phase 8: Run the blind judge

Start a fresh single `delegate_task` child. Provide only:

- The frozen task contract.
- The frozen rubric.
- Candidate A, B, and C.
- Equal deterministic check results when applicable.

Do not reveal contestant names, lenses, model discussions, spawn order, timing, transcripts, or the private mapping.

Require exactly this verdict structure:

```text
| Candidate | <criterion 1> | <criterion 2> | ... | Total /100 |
|---|---:|---:|---:|---:|
| A | ... |
| B | ... |
| C | ... |

Winner: A, B, or C
Confidence: high, medium, or low
Rationale: concise evidence tied to the rubric
Runner-up value: specific reusable elements from losing entries
Risks: remaining weaknesses in the winner
```

The judge must choose exactly one winner. Break a numerical tie with the highest-weight criterion, then the safer and simpler deliverable.

Retry once only for infrastructure failure or an invalid verdict, such as missing scores, totals not equal to 100, no winner, multiple winners, or a revealed production bias. Never let the controller substitute itself as the blind judge.

## Phase 9: Run the champion revision

Hermes delegation returns child summaries and does not provide a continuation handle for the winning child. Start one fresh revision child.

Provide only:

- The original contract and rubric.
- The winning deliverable or neutral artifact path.
- The judge's evidence-based feedback.
- Named runner-up elements worth considering.
- The judge's listed risks.

Revision prompt:

```text
Preserve what already won. Make one bounded revision that fixes concrete risks
and adopts runner-up elements only when they improve the frozen rubric. Do not
restart the concept, add unrequested scope, or weaken satisfied constraints.
Return the complete revised deliverable, checks run, and remaining limitations.
```

If revision fails, retain the original winner and disclose the failed champion pass. Do not run a second creative tournament.

## Phase 10: Verify and promote

The controller must independently verify the revised champion against every contract item and run task-appropriate checks.

- Reject revision regressions and retain the original winner when necessary.
- For text tasks, return the verified champion directly.
- For artifact tasks, copy or apply only the verified champion to the real destination.
- Modify the real destination only when the original task authorized implementation.
- Keep privileged and externally visible actions in the controller under normal confirmation rules.
- Keep temporary candidates only when the user asks to compare them; otherwise remove tournament-owned temporary files after successful promotion.

## Final response template

Lead with the champion deliverable or its verified location.

Then report:

```text
Tournament report
- Confirmed model: <provider:model>
- Topology: concurrent batch or isolated waves
- Winning candidate: <A/B/C>
- Judge confidence: <high/medium/low>
- Champion revision: <what improved or why original was retained>
- Verification: <checks>
- Retries or failures: <none or details>
- Remaining limitations: <details>
```

Include the anonymous score table. Do not reveal the lens mapping, child identities, transcripts, temporary paths, hidden reasoning, or secrets.

## Smoke-test acceptance checklist

For the standard three-idea worksheet prompt, confirm:

- The model question happened first.
- No delegation occurred before confirmation.
- The active and inherited delegation model matched.
- Three complete entries returned.
- Lenses were distinct and private.
- Candidates were shuffled anonymously.
- Judge scores totaled 100 for each candidate.
- Exactly one winner was selected.
- A fresh revision child improved or safely retained the winner.
- The controller verified the final worksheet.
- The real workspace remained unchanged.

