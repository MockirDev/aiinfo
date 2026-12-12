---
name: aiinfo
description: Maintains a context file named AIINFO.md at the project root, so an AI reads it and starts work knowing the project instead of rediscovering it every session. Use when starting work in a project, at the end of any task that changes code, configuration, or the database, and when the user mentions AIINFO.md, project memory, or a context file. Creates the file, updates it with date and time stamps, and adds a "read AIINFO.md first" rule to the project's rule files.
---

# AIINFO — Project context file

`AIINFO.md` is the project's memory across sessions and across different AI tools. Its reader is an AI that has never seen the project and knows nothing of earlier conversations. Write everything in the file for that reader: after reading it, they should be able to start work knowing the project, without guessing.

## 1. When you start work

1. Look for the file at the project root, ignoring case (`AIINFO.md`, `aiinfo.md`). If it exists, use the name it already has; do not create a second file.
2. If the file exists and you have not read it in this session, read all of it before doing anything else.
3. If the file disagrees with the code, the code is right. Note the disagreement and fix it in the file at the end of the task.
4. If the file does not exist, create it as described in section 4.
5. Check the rule files as described in section 2.

## 2. Add the reading rule to the rule files

This skill only runs in the tool where it is installed. So that the file is also read when a different AI opens the project, write the rule into the project's own rule files.

1. Check which of these exist: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.cursor/rules/`, `.windsurfrules`, `.github/copilot-instructions.md`.
2. In each one that exists, search for the `AIINFO:START` marker. If it is missing, append the block below to the end of the file. If it is there, leave it alone unless it names the wrong file or is missing one of the rules below; in that case update only the text between the two markers.
3. If the `.cursor/rules/` folder exists, write the block to a separate file named `aiinfo.mdc` with `alwaysApply: true` in its frontmatter.
4. If none of them exist, create `AGENTS.md` at the root and write the block there. If your own tool reads a different file (for example `CLAUDE.md` for Claude Code), create that one too.
5. Leave everything else in the rule files untouched.

Use the file's actual name in the project inside the block:

```markdown
<!-- AIINFO:START -->
## Project context: AIINFO.md

- If you have not read `AIINFO.md` in this session, read all of it before doing anything else. Learn the project from this file; do not rediscover or assume anything it already states.
- If the file disagrees with the code, the code is right; fix the disagreement in the file.
- At the end of every task that changes code, configuration, the database, or infrastructure, update `AIINFO.md`: correct the relevant section in place, add a row with the date and time to the changelog, and refresh the "Last updated" line at the top.
- Do not write secrets such as passwords, API keys, tokens, or PINs in the file; write only the name of the variable.
<!-- AIINFO:END -->
```

## 3. Update after every task

Make the update before you tell the user the task is done.

**Tasks that need an update:** a change to code, configuration, the database schema, dependencies, or infrastructure; an architectural decision; a bug you found; an approach you tried and abandoned; work you left unverified.

**Tasks that do not:** answering a question, or reading that taught you nothing new about the project.

Steps:

1. Get the date and time from the system; do not guess. On Unix, `date "+%Y-%m-%d %H:%M"`; in PowerShell, `Get-Date -Format "yyyy-MM-dd HH:mm"`. If you cannot run commands, ask the user.
2. Correct the relevant section in place. Delete or rewrite information that is no longer true; do not add a new paragraph next to an old one that contradicts it. The file describes the current state, and history lives in the changelog.
3. For a new topic, open a new section and write `> Added: YYYY-MM-DD HH:MM` under its heading. If you changed an existing section, write `> Updated: YYYY-MM-DD HH:MM`.
4. If the change affects a row in the QUICK SUMMARY table, correct that row too.
5. Add newly found problems to OPEN ISSUES and remove the ones that are solved.
6. Add one row with the date and time to the top of the CHANGELOG table.
7. Refresh the "Last updated" line at the top of the file.

## 4. Creating the file for the first time

Scan the project first: dependency files, entry points, the directory layout, route, screen, and model definitions, the names of environment variables, the README, and any existing rule files. Write only what you see in the code. In a large project, write the skeleton, the quick summary, and the architecture straight away; fill in the topic sections as you work in each area, and list what is still missing under OPEN ISSUES.

Skeleton:

```markdown
# AIINFO.md — Project Context Map

> This file is kept for an AI seeing the project for the first time to read before starting work.
> It is updated after every task. If it disagrees with the code, the code is right.
> **Last updated: YYYY-MM-DD HH:MM** — <one sentence on what changed>

---

## 0. QUICK SUMMARY (READ THIS FIRST)

| Topic | Current state |
|---|---|
| App | <name, type, version and its source: `file:line`> |
| Stack | <language, framework, database> |
| Running it | <how development and production are started> |
| Do not touch | <legacy, fragile, or deliberately left as-is areas> |

---

## 1. WHAT THE PROJECT IS
## 2. ARCHITECTURE
## 3. DIRECTORY LAYOUT
## 4. <Topic sections: API, data model, screens, payments, deployment; whatever the project has>

---

## OPEN ISSUES AND KNOWN BUGS

### Critical
### Medium
### Low

## CHANGELOG

| Date and time | Change |
|---|---|
| YYYY-MM-DD HH:MM | <what was done, related section: §N> |

## QUICK REFERENCE

<Commands, important file paths, names of environment variables>
```

## 5. Writing rules

- **Write what the code does not make obvious.** The most valuable information is why something was done that way, which decision was made, what must not be touched, which code is dead, and what was tried and dropped.
- **Give a source for each claim.** Cite the file path and line number: `backend/server.js:86-93`.
- **Mark what you have not verified.** If you did not run something and see it work, label it "not verified"; do not write a guess as if it were a fact.
- **Make warnings visible.** Start traps and contradictions with ⚠️.
- **Do not write secrets.** In place of a password, API key, token, or PIN, write only the name of the variable. The file is committed to the repository and shared with other tools.
- **Do not renumber sections.** Sections refer to each other as `§N`. A new topic section takes the next number and goes before OPEN ISSUES. The last three sections are unnumbered and always stay at the end.
- **Keep the file current, not long.** When a section holds only historical detail, cut it down to a few lines that describe the current state.
- **Language.** Keep the language of an existing file. Write a new file in the language the user is speaking, and translate the skeleton's headings and labels into it.