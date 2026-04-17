---
name: ai-native-audit
description: Diagnose how AI-friendly / Agent-ready a project is, and scaffold missing mechanisms (CLAUDE.md, agents, skills, hooks, rules, commands). Use when the user wants to "make a project more AI Native", "audit Agent friendliness", or "bootstrap .claude/ for a repo".
---

# AI-Native Audit & Scaffold

Audit any project against the AReaL AI-friendly reference model (8 dimensions) and interactively scaffold what's missing into the target project's `.claude/` directory.

Reference implementation: `D:\project_skills\AReaL\.claude\` — all templates in this skill are parameterized extracts from that directory.

## Workflow

### Step 1: Confirm target project

Ask the user for the target project root (absolute path). Default to the current working directory if the user doesn't specify. Verify the path exists with `Bash: ls <path>`.

### Step 2: Fingerprint the project

Launch an Explore subagent (thorough=medium) with this prompt:

> Read the target project and extract: (1) primary language(s), (2) package manager / build tool, (3) top-level module/package names (max 8), (4) how tests are run (command), (5) how to format/lint (command), (6) entry points (main binaries or scripts), (7) whether it's a git repo + remote URL. Return a compact JSON object. Do not recurse into `node_modules`, `.venv`, `dist`, `build`, `target`.

Store the result as `PROJECT_INFO`. Used later for template substitution.

### Step 3: Diagnose 8 dimensions (parallel reads)

Check each dimension against the target project. Use Glob/Read in parallel:

| # | Dimension | Check |
|---|-----------|-------|
| 1 | **Three-tier docs** | Existence of `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md` at root |
| 2 | **Domain expert agents** | Files matching `.claude/agents/*.md` — count & coverage vs top modules |
| 3 | **Task skills** | Directories matching `.claude/skills/*/SKILL.md` |
| 4 | **Hooks system** | `.claude/settings.json` has `hooks.PostToolUse` or `PreToolUse` entries |
| 5 | **Rules library** | Files matching `.claude/rules/*.md` |
| 6 | **Workflow commands** | Files matching `.claude/commands/*.md` |
| 7 | **Automation tooling** | `.pre-commit-config.yaml` OR CI config (`.github/workflows/*.yml`, `.gitlab-ci.yml`) OR test markers documented |
| 8 | **AI-optimized doc style** | Read root `CLAUDE.md` (if present) and check for: structured headings (WHAT/WHY/HOW or similar), decision tables, explicit file-path references |

For each dimension, record one of: `OK` (present and non-trivial), `PARTIAL` (exists but thin), `MISSING`.

### Step 4: Print diagnosis report

Render a compact table to the user:

```
Dimension                     Status   Notes
1. Three-tier docs            ❌ MISSING    No CLAUDE.md at root
2. Domain expert agents       ⚠️ PARTIAL    1/5 modules covered
3. Task skills                ❌ MISSING
4. Hooks system               ❌ MISSING
5. Rules library              ❌ MISSING
6. Workflow commands          ❌ MISSING
7. Automation tooling         ✅ OK         pre-commit + GitHub Actions
8. AI-optimized doc style     ⚠️ PARTIAL    CLAUDE.md lacks decision tables
Score: 1/8 OK · 2/8 PARTIAL · 5/8 MISSING
```

### Step 5: Ask what to scaffold

Use `AskUserQuestion` (multiSelect) to let the user pick which MISSING/PARTIAL dimensions to scaffold. Include an option "Scaffold all missing".

Also ask: for files that already exist, `(a) skip`, `(b) write .new next to it`, or `(c) overwrite` (default: `b`).

### Step 6: Scaffold

For each selected dimension, locate the template under this skill's `templates/` directory, substitute placeholders using `PROJECT_INFO`, and Write to the target project. Placeholders use `{{KEY}}` style:

| Placeholder | Source |
|-------------|--------|
| `{{PROJECT_NAME}}` | Target directory basename |
| `{{LANGUAGE}}` | PROJECT_INFO.language |
| `{{TEST_CMD}}` | PROJECT_INFO.test_cmd |
| `{{LINT_CMD}}` | PROJECT_INFO.lint_cmd |
| `{{MODULES}}` | PROJECT_INFO.modules (comma-joined) |
| `{{REPO_URL}}` | PROJECT_INFO.repo_url |
| `{{MODULE_NAME}}` | (per-expert-agent) one module from MODULES |

Dimension → files to scaffold:

1. `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md` (root)
2. `.claude/agents/planner.md`, `code-reviewer.md`, plus one `{{MODULE}}-expert.md` per module in PROJECT_INFO.modules (max 5)
3. `.claude/skills/create-pr/SKILL.md`, `review-pr/SKILL.md`, `add-feature/SKILL.md`
4. `.claude/settings.json` + `.claude/hooks/check-expert-update.sh` (mark +x if unix)
5. `.claude/rules/code-style.md`, `testing.md`
6. `.claude/commands/create-pr.md`, `gen-commit-msg.md`
7. Do NOT auto-modify CI. Instead write `AI_NATIVE_TODO.md` at target root with a concrete checklist (add pre-commit, add test markers, etc.)
8. Covered by dimension 1 templates (they're already AI-optimized)

### Step 7: Summary

Print the list of created / skipped / .new files with absolute paths. Suggest next steps:

- Open `CLAUDE.md` and fill project-specific constraints
- Run the new `/create-pr` command on a test branch to validate
- Re-run `ai-native-audit` to confirm score improved

## Hard constraints

- **Never overwrite** an existing file without explicit user choice in Step 5.
- **Never modify** CI config, `.pre-commit-config.yaml`, `package.json`, `pyproject.toml`, or anything outside `.claude/` and the three root markdowns. CI changes go into `AI_NATIVE_TODO.md`.
- **Leave no placeholders**: before writing each file, grep for `{{` in its content and refuse if any remain unresolved.
- If the target project is `D:\project_skills` itself (dog-fooding), still write to `.claude/` but WARN first — that's the skill's own host directory.

## Self-test

Run the diagnosis step against `D:\project_skills\AReaL` — it should return 8/8 OK. If any come back MISSING, the detection logic is wrong.
