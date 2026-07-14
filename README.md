# Tournament Mode for Hermes

Version 0.1.0

Tournament Mode gives one task to three independent Hermes subagents, compares their anonymous results with a fresh judge, and sends the winning entry through one focused revision. It is useful when variation and judgment matter enough to justify several model calls.

## How it works

1. The agent checks the active model and any delegation override, then asks which configured model to use.
2. If that model is not active, the workflow stops and gives you the `/model` command needed to switch before retrying.
3. The controller freezes your task, constraints, deliverable, and weighted judging criteria.
4. Three contestants receive the same contract in fresh contexts. Each gets a different task-appropriate working lens.
5. File-producing contestants work only in separate temporary directories.
6. The controller shuffles the entries and labels them Candidate A, B, and C.
7. A fresh judge scores the anonymous entries and selects one winner.
8. A fresh revision subagent receives the winner, judge feedback, and useful runner-up elements.
9. The controller verifies and delivers or promotes only the champion.

The workflow normally uses five delegated calls: three contestants, one judge, and one champion revision. Retries add calls.

## Requirements

- Hermes Agent with the `clarify` and `delegation` toolsets enabled.
- `delegate_task` access and capacity for three successful contestants.
- A configured provider and model that support the requested task.
- File or terminal tools when the task must inspect inputs or create artifacts.
- Enough permissions for the final controller action.

Hermes must be restarted or a new session opened if a newly copied skill is not discovered immediately.

## Install in the default profile

Copy the complete `tournament-mode` folder into the active Hermes home:

```text
$HERMES_HOME/skills/tournament-mode/
```

For the default profile, this is normally:

```text
~/.hermes/skills/tournament-mode/
```

The installed layout must be:

```text
tournament-mode/
├── SKILL.md
├── README.md
├── tournament-mode-cheatsheet.html
└── references/
    └── AGENT_README.md
```

## Install in a named profile

Named profiles keep their own skill directories:

```text
~/.hermes/profiles/<profile>/skills/tournament-mode/
```

You can confirm the active profile and its home with:

```text
hermes profile
```

## Install on Windows

For the default profile, copy the folder to:

```text
%USERPROFILE%\.hermes\skills\tournament-mode\
```

If `HERMES_HOME` is set, use `%HERMES_HOME%\skills\tournament-mode\` instead.

## Safe updates

Before replacing an existing installation:

1. Confirm which Hermes profile is active.
2. Rename the current `tournament-mode` folder as a backup.
3. Copy the new folder into `skills/` without nesting it inside the backup.
4. Start a new session and verify `/tournament-mode` appears.
5. Keep the backup until the smoke test passes.

Do not merge individual files from different versions.

## Use it

Start a Hermes conversation and enter:

```text
/tournament-mode <your idea, concept, or task>
```

Tournament Mode is explicit-only. Ordinary prompts do not activate it automatically.

## Model selection on every run

The agent asks which configured model to use before it creates the task contract or launches contestants.

If your choice is already active and no differing delegation override is configured, the tournament continues. If you choose another configured model, the agent stops and returns a command such as:

```text
/model openrouter:provider/model-id
```

After switching, run the original `/tournament-mode ...` command again. This keeps model changes visible and prevents the skill from silently rewriting shared configuration.

If `delegation.provider` or `delegation.model` would route children somewhere else, manually remove or align those settings before retrying. The tournament will not run with mixed models.

Use `/model` in Hermes to see the active model and configured choices. Adding a new provider is outside this workflow and is handled with `hermes model` from a terminal.

## Smoke test

Copy and run:

```text
/tournament-mode Create a reusable one-page Markdown worksheet for choosing among three creative project ideas. Audience: a solo creator. It should take ten minutes to complete.
```

Expected stages:

- A model question appears before any delegation.
- A frozen task contract and weighted rubric.
- Three fresh contestants using the confirmed model.
- Three anonymous entries scored out of 100 by a fresh judge.
- One winning candidate and confidence level.
- One fresh champion revision followed by controller verification.
- A final deliverable and compact tournament report.

Contestants may run in waves when the profile allows fewer than three concurrent children. The result remains valid if contexts and temporary write areas stay isolated.

## Artifact safety

Contestants never write directly into the real project. They use separate opaque directories under the platform temporary directory. They may inspect approved inputs read-only or receive staged copies. Only the verified champion may be promoted, and only when the original task authorized changes.

Messaging, publishing, service restarts, credential changes, purchases, and other externally visible actions remain controller responsibilities under normal confirmation rules.

## Failure behaviour

- Missing `clarify` or `delegate_task`: stop with a compatibility message.
- Unknown active model: ask the user for the exact identifier; do not guess.
- Different selected model: provide `/model ...` and stop before delegation.
- Conflicting delegation override: explain the conflict and stop.
- Contestant infrastructure failure: retry once with the same contract and lens.
- Fewer than three successful entries: stop without judging.
- Invalid or infrastructure-failed judge: retry once.
- Champion revision failure: retain the original winner and disclose the failed revision.
- User interruption: active children may be cancelled; begin a fresh tournament rather than treating partial entries as complete.

## Field report

Use this template when comparing installations:

```text
Tournament Mode version: 0.1.0
Hermes version/build:
Operating system:
Hermes profile:
Active provider/model before invocation:
Model selected at the gate:
Delegation override present? If yes, value:
Test prompt:
Contestants completed (expected 3):
Concurrent or waves:
Candidate scores:
Judge confidence:
Was the champion revision useful? Why or why not?
Errors, interrupts, or permission blocks:
Unexpected behaviour:
Suggested change:
```

Keep the prompt and rubric with the report. Do not include private data, credentials, authentication files, or agent transcripts.

## Runtime validation status

This package was statically validated and browser-tested before release. A live Hermes tournament still needs to be completed on a machine with Hermes installed; record that first run with the field-report template above.

