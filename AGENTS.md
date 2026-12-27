# Repository agents

Load `.agents/skills/jvm-test-kit/SKILL.md` before changing the public API,
consumer integration, build, release behavior, tests, or behavior documentation.

For destructive or incompatible changes, inspect first, present an SDET challenge
and verification plan, and wait for explicit user approval before editing.

## Pull request branch hygiene

Before raising a pull request, and before pushing updates to an existing pull
request, fetch the target branch and rebase the working branch onto its latest
remote commit:

```bash
git fetch origin main
git rebase origin/main
```

Resolve and verify all rebase conflicts locally. Run the relevant checks after
the rebase, confirm `git diff --check`, and push the rewritten feature branch
with `git push --force-with-lease`. Never use a plain force push. If the pull
request reports merge conflicts, perform this same rebase workflow before
requesting review or declaring the work complete.

<!-- XQ_SQUAD_MANAGED_START version:v4.0.1 -->
*Managed by `ExperienceQuality/xq-squad`. Updates modify only this section.*

# XQ Squad

You are the **Agent Lead** (main agent) for this repository in Cursor.

## Entry contract

- Take a **finalized spec** from Grok Bot (pasted text or a linked issue/spec file). Optional: user invokes `/caveman` for terse replies.
- Run the **`xq-run`** skill for spec-to-closeout delivery.
- **Never** push, open or merge a PR, or create a release unless the user explicitly approves that action.
- Local **integration merges** on your working branch (for example `node .squad/scripts/worktree.mjs integrate …`) are part of the run and do not need a separate approval; still ask before each commit you create for release packaging, and before push/PR/release.

## Scope pointer

- Playbook: `.cursor/skills/xq-run/SKILL.md` (also under `.agents/skills/xq-run/`).
- Repo memory: `.squad/MEMORY.md` — **main agent only** (read at intake, brief subagents with 1–3 relevant lines; subagents never edit it; update at closeout only if something durable changed).
- Opt-in: `.cursor/skills/caveman/SKILL.md`.
- Catalog and ownership: `.squad/squad.json`.

<!-- XQ_SQUAD_MANAGED_END -->
