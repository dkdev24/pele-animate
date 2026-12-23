# AGENTS.md — pele-animate

Step-by-step animated Mermaid diagrams with icons, built on [Pele](https://github.com/obsidianmd/pele) (MIT). Unofficial add-on.
Positioning: step order, step playback and icons; not a theme package. First consumer: the Doverunner docs site.
Dev plan: `PLAN.md`. Owner: Daniel Kim (`dkdev24`). **Public repo and public npm package.**

## Layout

- `pele-animate.js` / `.css` — post-processor (`animate(svg)`, `watch(container)`)
- `docs/ko/` — Korean docs (`daniel-writing-style` skill; rewritten, not translated); site routes live under `site/src/routes/[[lang=lang]]/` (English at `/`, Korean at `/ko/`), UI strings in `site/src/lib/i18n.ts`. A new English doc needs a `docs/ko/` twin (`pnpm build` checks)
- `docs/` — the documentation (Markdown, single source: read on GitHub, shipped in npm, rendered by the site). Fenced `mermaid` blocks must render: `pnpm test`. Diagrams with `@{ icon }` use the ```` ```mermaid-icons live ```` fence (GitHub cannot draw icons)
- `skills/` — agent skills shipped in npm: `pele-animate` (adopt + verify), `diagram-step-order`; `.claude/skills/diagram-step-order` is a stub that points to it (a symlink breaks on Windows)
- `site/` — SvelteKit 3 site (deploys to pele-animate.danielkimdev.com on push to `main`); `DESIGN.md` is its look and feel; `pnpm build` runs its checks. `types/` — hand-written `.d.ts`. `tabler/` — generated, never hand-edit (`scripts/build-tabler.mjs`)
- `demo.html` — test page; serve with `python3 -m http.server`
- `PLAN.md` — phases and findings
- `SITE_DEV_PLAN.md` — plan for the public site (pele-animate.danielkimdev.com, SvelteKit), docs and skills (progress in `HANDOFF.md`). `SITE_FRAMEWORK_RESEARCH.md` — why SvelteKit
- `CHANGELOG.md` — public, Keep a Changelog format; add an entry with every release (no internal names)

## Working agreements

- Source stays valid Mermaid (extensions only via Mermaid's own `@{ icon }` syntax or `%%` comments).
- Prefer the post-processor and Pele's public `icons` option; fork Pele only per PLAN.md phase 5.
- Idle state = finished still frame; honor `prefers-reduced-motion`.
- pnpm workspace (`.`, `site`); `pnpm test` before committing. Pin `pele`; no new dependencies without need. The package itself is plain ESM, no build step.
- A breaking change needs a `CHANGELOG.md` entry (the migrating guide was dropped 2026-10-25: no outside users; restore it from git history when there are). Keep examples generic.
- Versioning: stay on 0.x. Never bump to 1.0.0 until Daniel says so. Consumers on `^0.x` need an explicit range bump per minor.
- Logs: `CHANGELOG.md` = what a user of the package or site sees (public, rendered at `/changelog/`); `WORKLOG.md` = internal why, decisions, test status. Don't duplicate; repo/CI/docs-wording tasks go in WORKLOG only.
- Company boundary: no Doverunner-internal identifiers in this repo.

## System Documents

- `HANDOFF.md`: read at the start of every session; update at the end (current version, Last Session, Next Actions, Open Issues). **Max 50 lines**, checked before saving. A snapshot, not a log: move outdated content into a new `WORKLOG.md` entry.
- `WORKLOG.md`: history. Do not load at session start; read only when version history matters. Append one entry per version milestone, or for content moved out of `HANDOFF.md`; never edit past entries. Version `x.x.x`: patch = small changes, minor = new subsystems, major = production-ready.
- `AGENTS.md` (this file): **max 80 lines**, only what every session needs. Put detail in a linked document.
