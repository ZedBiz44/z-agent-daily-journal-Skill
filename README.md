# Z Agent Daily Journal

This repository contains the ZedBiz skill for keeping a daily work journal in Notion. [SKILL.md](SKILL.md) is the authoritative source for journal behaviour.

## When to use

Use the skill when an agent has a verified result, an unresolved issue or work already in progress. It also checks for missing work during an existing recap. If nothing qualifies, it leaves the journal alone.

Do not use this skill for activity logs, technical records, management reports, scheduled reports, news, historical imports or changes to Notion permissions.

## Workspace setup

Keep the approved journal SOP, Notion workspace, exact database and data source, assigned agent label, technical record keepers and escalation contacts in private workspace instructions. Confirm the agent has its own approved connection. The skill stops if identity or destination is uncertain.

The journal uses Alberta dates. Match the Agent and Journal Date fields together and check Entry Key separately. The Name, Journal Status, Daily Summary and Source rules are in the skill. Existing workspace settings control schedules and delivery.

## Package and validate

Install only `SKILL.md` and the folder listed in [package-resources.txt](package-resources.txt) under `z-agent-daily-journal/`. The [Codex metadata](agents/openai.yaml) supplies the display name and invocation text. Keep private workspace settings and secrets outside this public repository.

Validate the package before use. Test one approved account. Verify an update preserves the original text and leaves exactly one matching page. A routine-only day must cause no write. Conflicting matches must stop the write. Confirm the saved page directly before wider rollout.

Changes to permissions, schedules, historical records or other agents require separate approval. Keep the previous package available for rollback. Never delete journal entries to undo a skill change.
