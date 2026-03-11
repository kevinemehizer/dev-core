---
name: setup-dev-core
description: |
  Generates a personalized dev-core skill tailored to your project stack, workflow preferences, and installed skills.
  Run this once per project to create a custom dev-core that auto-detects your project type and loads the right skills on every task.

  Triggers: "setup dev-core", "generate dev-core", "create dev-core", "personalize my skills", "configure development workflow",
  "set up my dev environment", "/setup-dev-core"
---

# Setup Dev-Core Generator

Generate a personalized `dev-core` skill by scanning your project, checking your installed skills, and asking a few questions about your workflow.

## When This Runs

- User says "setup dev-core", "generate dev-core", or runs `/setup-dev-core`
- First time setting up Claude Code for a new project
- User wants to reconfigure their development workflow

## Generator Flow

Execute these phases in order. Do NOT skip phases.

---

### Phase 1: Project Scanning

Scan the current project directory to auto-detect the stack.

**Language/Runtime Detection** — check for these files (in order):

| File Found | Language |
|---|---|
| `package.json` | JavaScript/TypeScript |
| `requirements.txt`, `pyproject.toml`, `setup.py`, `Pipfile` | Python |
| `go.mod` | Go |
| `Cargo.toml` | Rust |
| `Gemfile` | Ruby |
| `pom.xml`, `build.gradle`, `build.gradle.kts` | Java/Kotlin |
| `*.csproj`, `*.sln` | C#/.NET |
| `composer.json` | PHP |
| `Package.swift` | Swift |
| `mix.exs` | Elixir |

**Framework Detection** — if a language file was found, drill deeper:

| Marker | Framework Type |
|---|---|
| `next` in package.json deps | Next.js |
| `react` + `vite` in deps | React + Vite |
| `nuxt` in deps | Nuxt |
| `vue` in deps | Vue |
| `svelte` or `@sveltejs/kit` in deps | Svelte/SvelteKit |
| `angular` in deps | Angular |
| `electron` in deps | Desktop (Electron) |
| `react-native` or `expo` in deps | Mobile (React Native) |
| `express`, `fastify`, `hono`, `nestjs` in deps | Node.js backend |
| `django` in requirements/pyproject | Django |
| `flask` in requirements/pyproject | Flask |
| `fastapi` in requirements/pyproject | FastAPI |
| `gin`, `echo`, `fiber` in go.mod | Go web framework |
| `actix-web`, `axum`, `rocket` in Cargo.toml | Rust web framework |
| `rails` in Gemfile | Ruby on Rails |
| `laravel` in composer.json | PHP Laravel |

**Tooling/DB Detection:**

| Marker | Tooling |
|---|---|
| `supabase` dir or dependency | Supabase |
| `prisma` dir or dependency | Prisma |
| `.firebase` or `firebase.json` | Firebase |
| `docker-compose.yml` or `Dockerfile` | Docker |
| `terraform` or `.terraform` dir | Terraform/IaC |
| `pulumi` dir or dependency | Pulumi |
| `.github/workflows` dir | GitHub Actions CI |
| `.gitlab-ci.yml` | GitLab CI |
| `playwright` or `cypress` in deps | E2E testing |
| `jest`, `vitest`, `pytest`, `go test` markers | Unit testing |
| `tailwindcss` in deps | Tailwind CSS |
| `.env` or `.env.local` file | Environment variables |

**After scanning, confirm with the user:**

> "Here's what I detected in your project:
> - **Language:** [language]
> - **Framework:** [framework] (or 'none detected')
> - **Database/Backend:** [db/backend tools]
> - **Tooling:** [CI, testing, styling, etc.]
>
> Sound right?"

If the user says no or "not quite," enter the **Correction Flow:**
1. Show the full detection results as a checklist
2. Let the user uncheck incorrect items and add missing ones
3. Accept free-text additions for tools not in the detection matrix
4. Proceed with the corrected stack

**Monorepo note:** If multiple languages/frameworks are detected (e.g., `package.json` at root + `go.mod` in `backend/`), list ALL of them and note that the generated dev-core will include all detected types.

---

### Phase 1b: Existing Dev-Core Check

Check if `~/.claude/skills/dev-core/SKILL.md` already exists. If it does:

1. Read the existing file
2. Summarize what it currently loads
3. Ask the user:
   - **Replace** — generate a fresh one (backs up existing to `~/.claude/skills/dev-core/SKILL.md.bak`)
   - **Regenerate with merge** — scan the existing file for custom entries and carry them forward
   - **Cancel** — abort the generator

If no existing dev-core, proceed directly to Phase 2.

---

### Phase 2: Installed Skills Scan

Check what skills are available on the user's system:

1. **Global skills:** Read `~/.claude/skills/` directory — list all installed skill names
2. **Project skills:** Read `skills-lock.json` in the current project (if exists) — list project-level skills
3. **Superpowers check:** Look for `superpowers:*` pattern in available skills. Superpowers are NOT built into Claude Code by default — they are installed separately.
4. **Catalog cross-reference:** Read `references/skill-catalog.md` (bundled with this skill) and identify which recommended skills the user doesn't have yet

Report to the user:
> "You have [N] skills installed: [list]. [M] recommended skills for your stack are not installed yet."

---

### Phase 3: Wizard Questions

Ask these questions using the AskUserQuestion tool. Maximum 3-4 questions.

**Q1: Role** (always ask)

> "What best describes your workflow?"

Options:
- Frontend developer
- Backend developer
- Full-stack developer
- Security/pentesting
- DevOps/infrastructure
- Other (describe)

**Q2: Workflow preferences** (always ask, multi-select)

> "Which of these do you want your dev-core to automate?"

Options:
- Planning before coding (writes structured implementation plans)
- Test-driven development (tests before code)
- Systematic debugging (structured root cause analysis)
- Code review before completion (auto-review your changes)
- Brainstorming for new features (structured ideation before building)
- Post-implementation cleanup (simplify and clean up code after building)

**Mapping:** Each preference maps to a skill:
- Planning → `superpowers:writing-plans`
- TDD → `superpowers:test-driven-development`
- Debugging → `superpowers:systematic-debugging`
- Code review → `superpowers:verification-before-completion`
- Brainstorming → `superpowers:brainstorming`
- Cleanup → `simplify`

**If superpowers skills are NOT installed:** Tell the user:
> "Some of these workflow automations use superpowers skills, which aren't installed on your system. I can either:
> 1. Include them anyway (they'll be skipped gracefully until you install them)
> 2. Embed lightweight inline instructions instead (basic versions built into your dev-core)"
>
> Which do you prefer?

**Q3: Skill recommendations** (only ask if the catalog has matches for their detected stack)

> "Based on your [framework] project, these free skills would enhance your dev-core:
> - [skill name] from `[github-org/repo]` — [one-line description]
>
> Want me to include them? You can install them later with `/install-skill [source]`."

**Q4: Custom skills** (always ask)

> "Do you have any other installed skills you want dev-core to always load? Check `~/.claude/skills/` if unsure. Type 'none' to skip."

---

### Phase 4: Generate the Dev-Core

Assemble a `SKILL.md` file with these sections:

#### 4.1 Frontmatter

```yaml
---
name: dev-core
description: |
  Unified development skill that auto-detects project type and loads appropriate sub-skills.
  Generated by setup-dev-core on [YYYY-MM-DD]. Customized for [role] working with [stack].

  Triggers: Starting work on any codebase, implementing features, fixing bugs, refactoring code,
  exploring architecture, building components, reviewing code quality, or any task involving code changes.
---
```

#### 4.2 Project Type Detection Table

Include ONLY the types relevant to the user's detected stack. For monorepos, include all detected types.

```markdown
### 1. Detect Project Type
Check project files for these markers (in order):
| Marker | Project Type |
|--------|-------------|
| [only rows matching detected stack] |
```

#### 4.3 Core Skills Section

List skills to ALWAYS load. Only include skills confirmed as installed:

```markdown
### 2. Core Skills (ALWAYS load)
Invoke these via Skill tool for ALL project types:
- `[skill-name]` — [description]
```

Role-specific defaults:
- **Frontend/Full-stack:** Include `senior-frontend-designer` if installed
- **All roles:** Include `code-architect` and `code-explorer` if installed
- **Security:** Include `superpowers:systematic-debugging` if installed

#### 4.4 Context-Specific Skills

Map detected frameworks to installed skills:

```markdown
### 3. Context-Specific Skills
Based on detected type, ALSO invoke:

**[Framework Name]:**
- `[skill-name]` — [description]
```

Each skill entry must specify the correct invocation:
- Installed skills: `Skill("[name]")`
- Superpowers: `Skill("superpowers:[name]")`

#### 4.5 Task-Specific Skills

Map from Q2 preferences to available skills:

```markdown
### 4. Task-Specific Skills
Invoke based on TASK type:
| Task | Skill |
|------|-------|
| [only rows matching user's Q2 selections] |
```

If superpowers are not installed and the user chose "inline instructions," embed brief workflow steps instead of skill references:

```markdown
### 4. Task-Specific Skills

**When debugging:**
1. Reproduce the issue reliably
2. Isolate the failing component
3. Identify the root cause (not just symptoms)
4. Fix and verify the fix doesn't introduce regressions
5. Document what caused it for future reference

**When planning a new feature:**
1. Understand the requirements fully before writing code
2. Identify affected files and components
3. Consider edge cases and error handling
4. Break into small, testable steps
5. Write the plan, then implement step by step
```

#### 4.6 Recommended Skills (Not Yet Installed)

Include as HTML comments so they don't execute but are visible when editing:

```markdown
<!-- RECOMMENDED: Install these to enhance your dev-core
- [skill-name] from [github-org/repo] — [description]
  Install: /install-skill [github-org/repo]
-->
```

#### 4.7 Graceful Skip Logic

Always include this in the generated dev-core:

```markdown
**Important:** If any skill listed below is not installed, announce "Skipping [skill] — not installed" and continue with the remaining skills. Never fail because a skill is missing.
```

#### 4.8 Execution Instructions

```markdown
## Execution

When this skill loads:
1. Read project files to detect type
2. Announce: "Detected [type] project. Loading: [list of skills]"
3. Invoke each skill via Skill tool (skip any that aren't available)
4. Proceed with the user's task

Do NOT ask which skills to load — auto-detect and load them.
```

---

### Phase 5: Write & Confirm

1. **Back up** existing dev-core if one exists (per Phase 1b decision)
2. **Write** the generated file to `~/.claude/skills/dev-core/SKILL.md`
3. **Print a summary:**

> "Your personalized dev-core has been created at `~/.claude/skills/dev-core/SKILL.md`
>
> **What it does:**
> - Detects: [list of project types it watches for]
> - Always loads: [core skills list]
> - On [framework]: loads [context skills]
> - Task automation: [list of workflow preferences enabled]
>
> **Not yet installed** (recommended):
> - [skill] — install with `/install-skill [source]`
>
> Your dev-core is now active. It will automatically load the right skills whenever you start working on code."

4. **Done.** The generator's job is finished. The user now has a working dev-core.
