# Public Skill Catalog

Curated list of high-quality, publicly available Claude Code skills. The setup-dev-core generator cross-references this catalog against your detected stack to recommend relevant skills.

**Last updated:** 2026-03-11

## How This Works

When the generator detects your project stack, it checks this catalog for matching skills. If you don't have a recommended skill installed, it suggests it with the install command. Skills listed here are maintained by reputable organizations and install cleanly via Claude Code.

## Contributing

To add a skill to this catalog, submit a PR with:
- Skill name, GitHub source, target frameworks, and a one-line description
- The skill must have a valid `SKILL.md` at the repo root or in a subdirectory
- The skill must be publicly accessible (no private repos)

---

## Web / Frontend

| Skill | Source | For | Description | Last Verified |
|-------|--------|-----|-------------|---------------|
| vercel-react-best-practices | `vercel-labs/agent-skills` | React, Next.js | 58 performance rules across 8 categories | 2026-03-11 |
| vercel-composition-patterns | `vercel-labs/agent-skills` | React, Next.js | Component composition patterns that scale | 2026-03-11 |
| web-design-guidelines | `vercel-labs/agent-skills` | Any web project | Web design best practices and accessibility | 2026-03-11 |

## Database

| Skill | Source | For | Description | Last Verified |
|-------|--------|-----|-------------|---------------|
| supabase-postgres-best-practices | `supabase/agent-skills` | Supabase, PostgreSQL | Query performance, RLS, schema design, monitoring | 2026-03-11 |

## Tooling

| Skill | Source | For | Description | Last Verified |
|-------|--------|-----|-------------|---------------|
| excalidraw-diagram | `coleam00/excalidraw-diagram-skill` | Any project | Generate architecture diagrams as Excalidraw JSON | 2026-03-11 |
| firecrawl | `firecrawl/cli` | Web scraping | Web scraping, search, crawling, browser automation | 2026-03-11 |

---

## Framework-to-Skill Mapping

The generator uses this mapping to recommend skills based on detected frameworks:

```
next           → vercel-react-best-practices, vercel-composition-patterns, web-design-guidelines
react          → vercel-react-best-practices, vercel-composition-patterns, web-design-guidelines
react + vite   → vercel-react-best-practices, vercel-composition-patterns, web-design-guidelines
vue            → web-design-guidelines
svelte         → web-design-guidelines
angular        → web-design-guidelines
supabase       → supabase-postgres-best-practices
any web        → web-design-guidelines
```

Frameworks without specific skill recommendations (Python, Go, Rust, Ruby, etc.) rely on the built-in superpowers skills for workflow automation and the user's own installed skills.
