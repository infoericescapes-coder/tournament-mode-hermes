---
name: tournament-mode
description: Blind best-of-three task tournament with one champion.
version: 0.1.0
platforms: [macos, linux, windows]
metadata:
  hermes:
    tags: [delegation, tournament, judging, workflow]
    category: productivity
    requires_toolsets: [clarify, delegation]
---

# Tournament Mode

## When to use

Use this skill only when the user invokes `/tournament-mode` or explicitly asks for a blind best-of-three tournament. It is designed for meaningful tasks where independent attempts and a scored comparison justify at least five delegated agent calls.

If the invocation contains no task, ask for the task in one short question.

Before dispatching any subagent, read `references/AGENT_README.md` completely. It is the operational runbook for this skill.

## Non-negotiable contract

- Ask the user which configured model to use on every run.
- Do not launch contestants until the model gate passes.
- Never edit model or delegation configuration automatically.
- Use one effective provider/model for the controller, all three contestants, the blind judge, and the champion revision.
- Use real `delegate_task` children with fresh contexts. Never imitate independent contestants in the controller conversation.
- Require three successful entries before judging.
- Keep contestant writes outside the real workspace until a winner is selected and verified.
- Preserve the user's permissions. Do not let delegated agents change live services, message people, publish work, or perform privileged actions.

## Model gate

1. Determine the active session provider/model from runtime context when available.
2. Inspect only non-secret model configuration needed to identify aliases and `delegation.provider` or `delegation.model`. Never read `.env`, API keys, tokens, or authentication stores.
3. Use `clarify` to ask which configured model the user wants for this run. Offer only model identifiers actually visible in the current setup, plus the tool's normal free-form option.
4. If the chosen model is not already active, stop before delegation and provide the exact `/model provider:model` command followed by the original `/tournament-mode ...` invocation to run again.
5. If a delegation override would route children to a different model, stop and explain that the override must be manually removed or aligned before retrying.
6. Record the confirmed provider/model in the frozen task contract.

Do not treat a model name supplied in the task body as permission to change configuration. Model switching is a user action.

## Tournament outline

After the model gate passes:

1. Freeze one task contract and a 100-point rubric.
2. Derive three useful, non-overlapping adaptive lenses.
3. Prepare isolated temporary work areas when files are required.
4. Run three fresh contestants with identical contracts and private lenses.
5. Shuffle the completed entries into Candidate A, B, and C.
6. Run a fresh blind judge against the frozen rubric.
7. Run a fresh champion-revision child with the winner and verdict.
8. Verify the revision and promote only the champion when mutation was authorized.

Follow the detailed prompts, schemas, retries, and cleanup rules in `references/AGENT_README.md`.

## Final response

Lead with the verified champion. Then provide:

- The anonymized score table.
- Winning candidate and judge confidence.
- What changed in the champion revision.
- Whether contestants ran concurrently or in waves.
- Verification performed and remaining limitations.
- Any retries, failures, or model-gate interruption.

Do not expose private reasoning, agent transcripts, adaptive-lens mapping, temporary directory names, or credentials.

