# ai-native-project-skills

Claude Code skills for making any project more **AI Native / Agent friendly**.

## `ai-native-audit`

Audits a project against an 8-dimension reference model (derived from [AReaL](https://github.com/inclusionAI/AReaL)'s `.claude/` layout) and interactively scaffolds what's missing.

### Diagnosis dimensions

1. **Three-tier docs** — `CLAUDE.md` / `AGENTS.md` / `CONTRIBUTING.md`
2. **Domain expert agents** — `.claude/agents/*.md`
3. **Task skills** — `.claude/skills/*/SKILL.md`
4. **Hooks system** — `.claude/settings.json` + `.claude/hooks/`
5. **Rules library** — `.claude/rules/*.md`
6. **Workflow commands** — `.claude/commands/*.md`
7. **Automation tooling** — pre-commit, CI, test markers
8. **AI-optimized doc style** — structured headings, decision tables, explicit path refs

For each dimension the skill reports `OK / PARTIAL / MISSING`, then lets the user multi-select what to scaffold.

### Install

Into a user-scoped Claude Code skills directory:

```bash
# Linux/macOS
mkdir -p ~/.claude/skills
cp -r ai-native-audit ~/.claude/skills/

# Windows (PowerShell)
Copy-Item -Recurse ai-native-audit "$env:USERPROFILE\.claude\skills\"
```

Or project-scoped — drop the folder into `<project>/.claude/skills/`.

### Use

In any project, ask Claude Code:

> Run the `ai-native-audit` skill on this repo.

The skill will:
1. Fingerprint the project (language, modules, test/lint commands, repo URL)
2. Print an 8-dimension scorecard
3. Ask which missing dimensions to scaffold
4. Write parameterized templates into the target project's `.claude/` (and root `CLAUDE.md` etc.)
5. For CI / dependency / existing-file conflicts, output `AI_NATIVE_TODO.md` instead of touching them

### Safety defaults

- Never overwrites existing files without explicit user choice
- Never modifies CI config, `package.json`, `pyproject.toml`, or anything outside `.claude/` + the three root markdowns
- Refuses to write a file with unresolved `{{placeholders}}`

## Templates

See [ai-native-audit/templates/](ai-native-audit/templates/) for the full set — 13 parameterized files covering root docs, agents, skills, commands, rules, hooks, and a follow-up TODO list.

## Credit

The 8-dimension reference model is extracted from [AReaL](https://github.com/inclusionAI/AReaL)'s `.claude/` structure. Templates are parameterized distillations of AReaL's originals.

## License

MIT
