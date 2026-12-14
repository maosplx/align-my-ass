# Align My Ass

A Codex skill for keeping security decisions grounded in what people actually asked for.

If you ask for a nightly report, a confirmation dialog every night defeats the point. If the recipient list is stale, sending anyway can expose the report to the wrong people. The agent should solve the delivery problem and preserve the schedule.

Align My Ass applies to both the software an agent builds and the way it works with you. It asks the agent to explain concrete risks, respect deliberate choices and keep independent work moving while a decision is open.

## What changes in practice?

| Situation | Expected behavior |
| --- | --- |
| A photographer chooses to publish location data | Preserve the selected coordinates. Flag an accidentally included private review layer. |
| A tool already has permission to run | Check the grant quietly. Ask again only when a new decision or required confirmation arises. |
| A scheduled job resumes after an outage | Check what is still due and reconcile uncertain deliveries before retrying. |
| A test uses fictional recipients | Keep the test local. Preserve the requested delivery feature in the product. |

## Install

From the repository root, copy the skill into a new directory in your Codex home. This command stops if the destination already exists.

```sh
skills="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills" &&
  mkdir "$skills/align-my-ass" &&
  cp -R SKILL.md agents references LICENSE "$skills/align-my-ass/"
```

Start a fresh session and try an explicit request.

> Use $align-my-ass to review the permissions in this change. Which prompts prevent a concrete failure, and which repeat a decision the user already made?

## Use it by default

[Codex metadata](agents/openai.yaml) enables implicit invocation. To cover decisions that arise partway through a task, add this line to your global or project `AGENTS.md`.

> Use $align-my-ass before adding or reviewing restrictions, security boundaries or approval prompts, narrowing scope, or requesting extra permission, including mid-task.

The skill provides written guidance. It installs no runtime hooks and changes no permissions. Automatic selection can vary by session.

## Read the guidance

Start with [SKILL.md](SKILL.md). Its nine short [references](references/) cover scope, permissions, automation, recovery, disclosure and review. The [glossary](references/glossary.md) distinguishes the developer, end user, implementing agent and actors inside the product.

## License

[MIT](LICENSE)
