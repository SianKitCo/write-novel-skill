# write-novel — SianNovel authoring skill

Write original **Thai** web novels into [SianNovel](https://novel.siankit.com) with your own AI. This is the
standalone, installable version of the `write-novel` Agent Skill — the read → write → x-ray
consistency loop, literary-Thai style, bible/glossary consistency, and the content/cost
guardrails.

## Install

With the [`skills`](https://github.com/vercel-labs/skills) CLI (Claude Code and many other
agents):

```
bunx skills add SianKitCo/write-novel-skill -a claude-code      # this project
bunx skills add SianKitCo/write-novel-skill -g                  # or globally, into ~/.claude/skills/
```

Or install manually: copy `skills/write-novel/` into `~/.claude/skills/` (or a project's
`.claude/skills/`).

## Connect the authoring tools (MCP)

The skill writes through the `siannovel-authoring` MCP connector. Get access and full setup
steps at **https://novel.siankit.com/write**:

1. Ask the admin to add your Google email to the writer allowlist.
2. Add the connector:
   ```
   claude mcp add --transport http siannovel-authoring https://novel.siankit.com/api/mcp/mcp
   ```
3. Authorize in the browser with your allowlisted Google account.

## Guardrails

Written chapters land as **drafts** for a human to review and approve, and the skill
**never** triggers paid art/voice generation (there are deliberately no tools for it).
Authored content must be lawful to publish in Thailand — see
[`skills/write-novel/references/legal-safety.md`](skills/write-novel/references/legal-safety.md).

---

_Generated from the SianNovel source skill — do not edit here; edit the source and re-run
`make sync-skill`._
