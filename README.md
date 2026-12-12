# AIINFO

A skill that gives your project a memory AI tools can share.

The AI keeps a file named `AIINFO.md` at the project root. After every task it records what changed, with the date and time. The next session reads that file first and starts work already knowing the project, even when it is a different AI tool.

## Why

A new AI session knows nothing about your project. It either spends time exploring the code again or guesses, and guesses are where things go wrong: it rewrites code that was left alone on purpose, revives an approach you already abandoned, or misses a decision made three weeks ago.

`AIINFO.md` holds what the code alone does not show: why something was built that way, what must not be touched, which code is dead, which bugs are known, and what changed when.

## How it works

1. **Read first.** At the start of a session the AI looks for `AIINFO.md` and reads all of it before doing anything else.
2. **Create if missing.** If there is no file, the AI scans the project and writes one: a quick summary, the architecture, the directory layout, and topic sections.
3. **Update after every task.** When a task changes code, configuration, the database, or infrastructure, the AI corrects the relevant section in place, adds a dated row to the changelog, and refreshes the "Last updated" line.
4. **Write the rule into the project.** The AI adds a short "read `AIINFO.md` first" block to the project's rule files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, Cursor rules, and others). This is what makes the file work across tools: an AI that does not have this skill installed still reads the rule and follows it.

## Install

Clone the repository:

```bash
git clone https://github.com/mockirdev/aiinfo-skill.git
```

**Claude Code, for all your projects:**

```bash
mkdir -p ~/.claude/skills
cp -r aiinfo-skill/aiinfo ~/.claude/skills/
```

**Claude Code, for one project:**

```bash
mkdir -p .claude/skills
cp -r aiinfo-skill/aiinfo .claude/skills/
```

**Other tools:** if your tool loads skills in the `SKILL.md` format, copy the `aiinfo` folder into that tool's skills directory.

## Using it

Open a project and start working. The skill is triggered when work begins in a project and when a task ends. You can also ask for it directly:

```
Create AIINFO.md for this project.
```

On first use in a project, expect two changes: a new `AIINFO.md` at the root, and a short block appended to your rule files. If the project has no rule file at all, the skill creates `AGENTS.md`.

Commit both. The file is only useful to the next session if it is in the repository.

## What AIINFO.md looks like

A shortened example:

```markdown
# AIINFO.md — Project Context Map

> **Last updated: 2026-03-14 16:42** — moved auth to refresh tokens

## 0. QUICK SUMMARY (READ THIS FIRST)

| Topic | Current state |
|---|---|
| App | `shopapi` — Node.js / Express, version 2.3.0 (`package.json:3`) |
| Database | PostgreSQL via Prisma; production migrations are applied by hand |
| Do not touch | `routes/v1/` — legacy, still called by the admin panel |

## OPEN ISSUES AND KNOWN BUGS

### Critical
1. ⚠️ Refresh tokens are not revoked on password change (`auth/session.js:41-58`).

## CHANGELOG

| Date and time | Change |
|---|---|
| 2026-03-14 16:42 | Access tokens now expire after 15 minutes; refresh flow added (§6) |
| 2026-03-12 10:05 | Dropped the Redis cache for product lists; it served stale prices (§4) |
```

A real file also has sections for the architecture, the directory layout, and each area of the project.

## Without skill support

If your tool does not load skills, you can still use the idea. Paste this block into the rule file your tool reads, then ask the AI to create `AIINFO.md`:

```markdown
<!-- AIINFO:START -->
## Project context: AIINFO.md

- If you have not read `AIINFO.md` in this session, read all of it before doing anything else. Learn the project from this file; do not rediscover or assume anything it already states.
- If the file disagrees with the code, the code is right; fix the disagreement in the file.
- At the end of every task that changes code, configuration, the database, or infrastructure, update `AIINFO.md`: correct the relevant section in place, add a row with the date and time to the changelog, and refresh the "Last updated" line at the top.
- Do not write secrets such as passwords, API keys, tokens, or PINs in the file; write only the name of the variable.
<!-- AIINFO:END -->
```

## Good to know

- **No secrets.** The skill tells the AI to write the names of environment variables, never their values. If you already keep a similar file by hand, check it for keys and passwords before you commit it.
- **The code wins.** When the file and the code disagree, the AI trusts the code and corrects the file.
- **Current state, not history.** Outdated information is rewritten in place. History lives in the changelog, so the file stays readable as the project grows.
- **Existing files are respected.** If your project already has `aiinfo.md` in lowercase, the skill uses it and does not create a second file. It keeps the language the file is written in.

## Türkçe

Skill'in Türkçe sürümü `tr/aiinfo/SKILL.md` dosyasındadır. Kurmak için `aiinfo` yerine `tr/aiinfo` klasörünü kopyalayın:

```bash
cp -r aiinfo-skill/tr/aiinfo ~/.claude/skills/
```

## License

MIT. See [LICENSE](LICENSE).