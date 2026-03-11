# setup-dev-core

A Claude Code skill that generates a personalized **dev-core** — a skill that auto-detects your project type and loads the right tools for every task.

## What This Does

Your dev-core is like a project-aware assistant that knows your stack. When you start working on code, it automatically:

1. Detects your project type (language, framework, database, tooling)
2. Loads the right skills for that stack
3. Activates your preferred workflow automations (TDD, debugging, planning, etc.)

Every developer's setup is different. Instead of shipping a one-size-fits-all config, this skill **generates** a dev-core customized to your specific project and preferences.

## Install

```bash
claude install-skill kevinemehizer/dev-core
```

## Usage

Run the generator in any project:

```
/setup-dev-core
```

The wizard will:
1. **Scan your project** — detects language, framework, database, and tooling
2. **Check your installed skills** — sees what's already available
3. **Ask 3-4 questions** — your role, workflow preferences, and any custom skills
4. **Generate your dev-core** — writes `~/.claude/skills/dev-core/SKILL.md`

That's it. Your dev-core is now active and will automatically load the right skills whenever you work on code.

## What Gets Detected

### Languages
JavaScript/TypeScript, Python, Go, Rust, Ruby, Java/Kotlin, C#/.NET, PHP, Swift, Elixir

### Frameworks
Next.js, React + Vite, Vue, Nuxt, Svelte/SvelteKit, Angular, Electron, React Native/Expo, Express, Fastify, Hono, NestJS, Django, Flask, FastAPI, Gin, Echo, Fiber, Actix-web, Axum, Rocket, Rails, Laravel

### Tooling
Supabase, Prisma, Firebase, Docker, Terraform, Pulumi, GitHub Actions, GitLab CI, Playwright, Cypress, Jest, Vitest, Pytest, Tailwind CSS

## Workflow Automations

The wizard asks which workflows you want automated. These map to skills that load based on task type:

| Workflow | What It Does |
|----------|-------------|
| Planning | Writes structured implementation plans before coding |
| TDD | Enforces test-first development |
| Systematic debugging | Structured root cause analysis |
| Code review | Auto-reviews your changes before completion |
| Brainstorming | Structured ideation before building new features |
| Cleanup | Simplifies and cleans up code after implementation |

These use [superpowers skills](https://github.com/anthropics/courses) if installed. If you don't have superpowers, the generator embeds lightweight inline instructions instead — you still get value either way.

## Recommended Skills

Based on your stack, the generator may recommend public skills from the community:

| Skill | Source | Best For |
|-------|--------|----------|
| vercel-react-best-practices | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | React/Next.js |
| vercel-composition-patterns | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | React/Next.js |
| web-design-guidelines | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Any web project |
| supabase-postgres-best-practices | [supabase/agent-skills](https://github.com/supabase/agent-skills) | Supabase/PostgreSQL |

Install any of these separately:
```bash
claude install-skill vercel-labs/agent-skills
```

## Re-running the Generator

You can run `/setup-dev-core` again at any time. If a dev-core already exists, you'll be asked to:
- **Replace** — fresh generation (existing file backed up)
- **Merge** — carry forward custom entries into the new generation
- **Cancel** — keep what you have

## How It Works

The generated dev-core is a plain `SKILL.md` file at `~/.claude/skills/dev-core/SKILL.md`. It has no runtime dependency on this generator — you can edit it by hand, copy it to other machines, or share it with teammates.

If a referenced skill isn't installed, the dev-core skips it gracefully and continues. Nothing breaks.

## Contributing

PRs welcome for:
- **New language/framework detection** — add markers to the detection matrix
- **New public skills** — add entries to `references/skill-catalog.md`
- **Bug fixes** — if detection is wrong for your stack, let us know

## License

MIT
