# AGENTS.md — pele-animate

Step-by-step animated Mermaid diagrams with icons, built on [Pele](https://github.com/obsidianmd/pele) (MIT). Unofficial add-on.
Positioning: step order, step playback and icons; not a theme package. First consumer: the Doverunner docs site.
Dev plan: `PLAN.md`. Owner: Daniel Kim (`dkdev24`). **Public repo and public npm package.**

## Layout

- `pele-animate.js` / `.css` — post-processor (`animate(svg)`, `watch(container)`)
- `docs/ko/` — Korean docs (`daniel-writing-style` skill; rewritten, not translated); site routes live under `site/src/routes/[[lang=lang]]/` (English at `/`, Korean at `/ko/`), UI strings in `site/src/lib/i18n.ts`. A new English doc needs a `docs/ko/` twin (`pnpm build` checks)
- `docs/` — the documentation (Markdown, single source: read on GitHub, shipped in npm, rendered by the site). Fenced `mermaid` blocks must render: `pnpm test`. Diagrams with `@{ icon }` use the ```` ```mermaid-icons live ```` fence (GitHub cannot draw icons)
- `skills/` — agent skills shipped in npm: `pele-animate` (adopt + verify), `diagram-step-order`; `.claude/skills/diagram-step-order` is a stub that points to it (a symlink breaks on Windows)
- `site/` — SvelteKit 3 site (S5 done; deploys to pele-animate.danielkimdev.com on push to `main`); `DESIGN.md` is its look and feel; `pnpm build` runs its checks. `types/` — hand-written `.d.ts`. `tabler/` — generated, never hand-edit (`scripts/build-tabler.mjs`)
- `demo.html` — test page; serve with `python3 -m http.server`
- `PLAN.md` — phases and findings
- `SITE_DEV_PLAN.md` — plan for the public site (pele-animate.danielkimdev.com, SvelteKit), docs and skills; S0–S5 done; S6/S7 next. `SITE_FRAMEWORK_RESEARCH.md` — why SvelteKit
- `CHANGELOG.md` — public, Keep a Changelog format; add an entry with every release (no internal names)

## Working agreements

- Source stays valid Mermaid (extensions only via Mermaid's own `@{ icon }` syntax or `%%` comments).
- Prefer the post-processor and Pele's public `icons` option; fork Pele only per PLAN.md phase 5.
- Idle state = finished still frame; honor `prefers-reduced-motion`.
- pnpm workspace (`.`, `site`); `pnpm test` before committing. Pin `pele`; no new dependencies without need. The package itself is plain ESM, no build step.
- A breaking change needs a `CHANGELOG.md` entry (the migrating guide was dropped 2026-10-25: no outside users; restore it from git history when there are). Keep examples generic.
- Versioning: stay on 0.x. Next release is 0.19.2 or 0.20.0; never bump to 1.0.0 until Daniel says so. Consumers on `^0.x` need an explicit range bump per minor.
- Logs: `CHANGELOG.md` = what a user of the package or site sees (public, rendered at `/changelog/`); `WORKLOG.md` = internal why, decisions, test status. Don't duplicate; repo/CI/docs-wording tasks go in WORKLOG only.
- Company boundary: no Doverunner-internal identifiers in this repo.

## System Documents

Two documents maintain cross-session state. Read `HANDOFF.md` at the start of every session; read `WORKLOG.md` only when version history matters. Update them at the end.

### HANDOFF.md

- Location: `HANDOFF.md`
- Purpose: Cross-session context memory.
- Contains: current version, project status, last session summary, next actions, open issues, key paths.
- **Max 50 lines.** It is a snapshot, not a log; superseded content moves to `WORKLOG.md`.
- **Read at the start of every session.**
- **Update at the end of every session.** Replace Last Session and Next Actions; append to Open Issues as needed.

### AGENTS.md

- Location: `AGENTS.md`
- **Max 80 lines.** Only what is needed at session start; detail goes to `PLAN.md` or `WORKLOG.md`.

### WORKLOG.md

- Location: `WORKLOG.md`
- Purpose: Persistent project history, one entry per version milestone (date, changes, status).
- **Do not load at session start.** Append at milestones; never edit past entries.
- Version format `x.x.x`: patch = small changes, minor = new subsystems, major = production-ready.
