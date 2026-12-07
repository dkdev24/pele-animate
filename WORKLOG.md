# WORKLOG.md

Persistent project history. Append entries; do not edit past entries.

---

## v0.1.0 — Repository Initialization

**Date:** 2026-10-21

### Changes

- Prototype post-processor for Pele SVG (edge draw-in, node stagger, hover edge dots, reduced-motion).
- `demo.html` with a flowchart and a sequence diagram.
- `PLAN.md` dev plan; private repo `dkdev24/pele-animate`.

### Status

Prototype only; glyph packs and choreography pending.

---

## v0.2.0 — Glyph registry

**Date:** 2026-10-21

### Changes

- `glyphs.js`: `registerGlyphs`, `icons` resolver, 6 glyphs; demo uses Pele's `@{ icon }` syntax.

### Status

Glyphs render in stock Pele; size capped at Pele's 48px icon box (fork `shapes` hook is the fix, PLAN phase 5).

---

## v0.3.0 — Sequenced choreography

**Date:** 2026-10-21

### Changes

- BFS timeline for flowcharts, message-order timeline for sequence diagrams, `%% pa:` pinning, WAAPI token loop on hover/focus, `pa-done` skips the intro after resize re-render.
- Fixed dashed edges turning solid after draw-in (dash now lives in the keyframes).

### Status

Timeline and tokens verified numerically; visual polish (phase 3) pending.

---

## v0.4.0 — Scene frame

**Date:** 2026-10-22

### Changes

- `.pa-scene` panel + theming vars, dark mode, `replay()` on click/Enter, focusable container.

### Status

Ready to integrate into docs-starlight (phase 4).

---

## v0.5.0 — docs-starlight trial

**Date:** 2026-10-22

### Changes

- Scene theme vars wrapped in `:where()` so a host stylesheet can override them.
- Trial integration in docs-starlight (branch, not merged); opt-in via `mermaid animate` fence.

### Status

Works in a built preview, light and dark. Not yet reviewed by Daniel; plain diagrams without icons.

---

## v0.6.0 — Fork spike

**Date:** 2026-10-22

### Changes

- `fitGlyphs()` + `.pa-art`: large frameless glyphs from stock Pele `h:` sizing. Fork judged unnecessary for size.

### Status

Big glyph look achieved; stroke weight and routing polish pending.

---

## v0.7.0 — Glyph redraw

**Date:** 2026-10-22

### Changes

- Thin-stroke glyph group, richer player/phone, panel-colored edge-label backgrounds, Multi-DRM demo with bidirectional edges.

### Status

Big-glyph scenes look close to the Lab cards; wide nodes and more glyphs pending.

---

## v0.8.0 — DoveRunner preset pack

**Date:** 2026-10-22

### Changes

- `preset-doverunner.js`: package, token, lock, database, bits-a, bits-b glyphs; FWM and packaging demo scenes.

### Status

Generic core plus preset split in place; packaging (phase 6) pending.

---

## v0.8.1 — Packaging

**Date:** 2026-10-22

### Changes

- Package exports, README, LICENSE; tarball verified in a clean Vite app. Version in package.json is 0.8.0; not published.

### Status

Publishable; waiting on the publish decision.

---

## v0.8.2 — Long-diagram pacing

**Date:** 2026-10-22

### Changes

- `MAX_INTRO` caps the intro for long diagrams; smaller scene padding on phones; README disclaimer.

### Status

All 52 docs-starlight diagram pages mount in the trial branch.

---

## v0.9.0 — Public release

**Date:** 2026-10-22

### Changes

- Repo made public, first npm publish (`pele-animate`). Internal repo paths removed from docs.

### Status

Public; docs-starlight switches from the vendored copy to the package.

---

## v0.10.0 — Docs diagram glyphs

**Date:** 2026-10-22

### Changes

- New glyphs: `cloud` (`glyphs.js`); `video`, `media`, `encoder`, `storage`, `plugin`, `variants`, `watermark` (`preset-doverunner.js`). README glyph list updated.
- `animate()` equalizes sequence participant box heights per row (`equalizeActors`); scene CSS bolds group/box titles.
- Checked: sequence-diagram participants ignore `@{ icon }` (Pele renders the id letters), so glyphs apply to flowcharts only.

### Status

Published to npm; docs-starlight installed it (`^0.10.0`).

---

## v0.11.0 — Step-by-step playback

**Date:** 2026-10-24

### Changes

- `watch()`: click/Enter enters step mode (previous / play-pause / next bar, Space, ←/→, Esc, ✕ to leave). One step per BFS level or sequence message; `animate()` exposes `svg.paSteps`. `{ controls: false }` keeps click-to-replay.
- README "Compare" section: Mermaid vs Pele vs pele-animate, animated GIFs in `examples/` (`compare.html`, `capture.sh`; images use absolute raw URLs so the npm page shows them).

### Status

Published to npm and GitHub release. docs-starlight bumped to `^0.11.0` (`29b0133`, pushed to main).

---

## v0.12.0 — Edge pins, step-order skill

**Date:** 2026-10-24

### Changes

- `%% pa: 3=A>B` pins the edge from A to B to a step (`parseOrder` returns `'X>Y'` keys; `animate()` uses them for intro timing and step mode). `svg.paSteps` documented.
- `.claude/skills/diagram-step-order/` (`SKILL.md`, `steps.js`): method for reviewing diagram step order against page text. Repo only, not in the npm `files`.
- Step controls: SVG icons and a host-margin reset so the buttons align; previous/next use `aria-disabled` so their own tooltip shows.

### Status

Published to npm and GitHub release; docs-starlight bumped to `^0.12.0`.

---

## v0.13.0 — Tabler packs, doverunner- namespace

**Date:** 2026-10-24

### Changes

- `pele-animate/tabler/<category>`: 4,368 Tabler Icons (MIT, 3.49.0) outline icons in 36 category modules, generated by `scripts/build-tabler.mjs`; stroke width via `--pa-stroke`; `registerTabler()`; notice in `THIRD-PARTY-NOTICES.md`.
- All 20 illustrated glyphs renamed `doverunner-<name>` and moved into `preset-doverunner.js`; `glyphs.js` is registry only. `icons()` returns a neutral rounded square for unknown names (Pele ships no icons).
- docs-starlight diagrams migrated to the new names (238+ uses, 34 files).

### Status

Breaking for `^0.12` consumers (icon names, glyphs moved). Published to npm and GitHub release; docs-starlight must bump to `^0.13.0`.

---

## Site planning (unversioned)

**Date:** 2026-10-24

### Changes

- `SITE_DEV_PLAN.md`: plan for pele-animate.danielkimdev.com, the single-source `/docs`, and agent skills (phases S0 to S8).
- `SITE_FRAMEWORK_RESEARCH.md`: researched Astro alternatives; spiked SvelteKit 3 and Nuxt 4 + Nuxt Content in scratch dirs (docs from outside the app, `live` fence, 4,368-icon browser, cold JS per route). Decision: **SvelteKit 3** with `adapter-static`; Astro is the fallback.
- README now uses Tabler `computers` icons in its example; `a3.gif` regenerated.

### Status

Planning only, no code in the repo beyond docs. No npm release since 0.13.0. Open decisions in `SITE_DEV_PLAN.md` §13.

---

## S0 to S2 — foundation, types, docs, skills (unversioned, unreleased)

**Date:** 2026-10-24

### Changes

- pnpm workspace (`.`, `site`), CI workflow, root `wrangler.toml`, placeholder `site/`; `npm pack` file list unchanged by the migration.
- `types/*.d.ts` wired through `exports` (type-checked from a packed tarball).
- `docs/` (16 pages) and a short README; `scripts/check-docs.mjs` (`pnpm test`) renders every Mermaid fence and checks icon names.
- `skills/pele-animate` (`verify.js`, generated `references/categories.md`) and `skills/diagram-step-order` (moved from `.claude/skills`, symlinked back).
- Skill test: a fresh subagent with only the installed skill built a working 3-icon, 3-step diagram in an empty Vite app; verify output `{diagrams:1, steps:[3], emptyIcons:[], fallbackIcons:[]}`, independently re-checked.

### Status

Committed and pushed; not published to npm (next release 0.14.0). Cloudflare Pages project created by Daniel afterwards (https://pele-animate.pages.dev/, placeholder). S3 on hold.

---

## v0.14.0 — Types, docs, agent skills

**Date:** 2026-10-24

### Changes

- `types/` (TypeScript declarations), `docs/` (16 pages) and `skills/` (`pele-animate`, `diagram-step-order`) shipped in the npm package; short README; pnpm workspace, CI, placeholder site on Cloudflare Pages.
- npm `description` and README now describe it as step order, step playback and icons (not a theme package).

### Status

Tagged and pushed; npm publish and GitHub release follow. Site (S3) on hold pending upstream reply.

---

## S3 — site shell (unversioned; site deploys on push)

**Date:** 2026-10-24

### Changes

- `site/`: SvelteKit 3 + adapter-static; docs rendered from `../docs`; live diagrams; intro, changelog, RSS, `llms.txt`, `.md` siblings, sitemap, 404; `DESIGN.md`; `site/scripts/check-site.mjs` in `pnpm build`.
- Gotchas hit: TypeScript 7 breaks SvelteKit's tsconfig loading (pin 6); rest params keep the trailing slash under `trailingSlash: 'always'` (use `[slug]`); `+server.ts` endpoints need their own `prerender = true`.

### Status

Live on pele-animate.pages.dev, verified. Custom domain, `/icons`, `/playground`, e2e tests pending.

## S4 + v0.15.0 — icon browser, `prepare()`

**Date:** 2026-10-24

### Changes

- `prepare(source)` export: pads icon-node labels narrower than `h` (non-breaking spaces between zero-width word joiners, since Pele trims plain whitespace). Cause: Pele sizes an icon node's layout box from its label but draws the icon at `h`, so edge ends and arrowheads landed under the icon. Use `mount(el, prepare(src), { icons })`; pass the original `src` to `watch()`. Width is an estimate (about 7 px per character); a Pele fix (`max(label, h)`) would make it unnecessary.
- Site: `/icons` browser and `/icons.json`. `build-tabler.mjs` also reads the npm `@tabler/icons` package (categories and tags from its `icons.json`) and emits `icons.json`.

### Status

Not yet verified: label-less icon nodes, circle forms, phone width. Consumers on `^0.13` or `^0.14` need an explicit range bump and the `prepare()` call.

## S5 — playground (unversioned; site deploys on push)

**Date:** 2026-10-24

### Changes

- `/playground`: textarea editor (no CodeMirror yet), preview mounts the real `prepare()` + `mount()` + `watch()` into a fresh node per render (250 ms debounce), controls for stroke, preview width, custom `--pa-solid`/`--pa-light`, step controls on/off, examples menu from the docs' `live` fences, share link (`?s=` plain base64url: a `#` fragment made the prerender link check fail), Copy Mermaid, Copy code snippet. Unknown icon names are flagged from `icons.json`; Pele parse errors show inline. Icon packs load by the names used.
- Docs: every live example gets an "Open in playground" link.

### Status

Verified: docs link opens the diagram, edit re-renders, bad icon warning, parse error inline. Not done: CodeMirror completion and lint of pins, Download SVG, own light/dark toggle (follows the site), tabs at phone width not checked, e2e tests.

## v0.16.0 — more diagram types

**Date:** 2026-10-24

### Changes

- New animated types: `architecture-beta`, `stateDiagram-v2`, `C4Context`, `block-beta`, `classDiagram`, `erDiagram` (flowchart-style BFS; `endpoints()` reads each type's edge-id pattern, `geoEndpoints()` reads state edges from the path geometry), and `timeline`, `journey`, `gitGraph`, `gantt` (`sequentialSteps()`: one step per item in reading order, no pins).
- CSS: text drawn with `var(--_bg)` on solid fills now uses the panel surface (it was transparent).
- Playground `/playground` and its docs links (S5) shipped before this release.

### Status

Checked on small examples in dark mode only; light mode, long diagrams, composite states, C4 boundaries, cherry-picks, Korean docs and e2e are untested.

## v0.16.1 — journey at narrow widths

**Date:** 2026-10-24

### Changes

- `sequentialSteps()` handles Pele's vertical journey layout (`pele-journey-step` nodes with the face inside, separate edge paths). Docs: the diagram-type examples were rewritten as 5 to 7 step stories with pins.

### Status

Checked at 1280 px and 400 px; light mode untested.

## Playground colours and example titles (unversioned; site deploys on push)

**Date:** 2026-10-24

### Changes

- Colour controls: five pickers (`--pa-solid`, `--pa-light`, `--pele-surface`, `--pa-bg`, `--pele-fg`) set inline on the `.pa-scene` element, initial values read from the computed theme, Reset clears. The old two-picker version looked broken because `--pa-light` only fills groups and the background and node fill were never overridden.
- Examples menu: each `live` fence carries `title="Type: what it shows"` (parsed in `getExamples()`), grouped by docs page with `<optgroup>`.

### Status

Checked in a local build (dark theme). Light theme, phone width for the new colour fieldset and e2e tests are untested.

## v0.16.2 — edge pins in either order

**Date:** 2026-10-24

### Changes

- `animate()`: an edge pin `X>Y` also matches `Y>X` when the diagram has no opposite edge (`pinOf`). Pins written against the recorded order (class and ER relationships, undirected architecture edges) were ignored, so every edge showed with step 1. Documented in `step-order.md`.

### Status

Checked on class, architecture and state repro cases and the step-order flowchart examples; ER with both directions present untested.

## Unreleased — site redesign (Bloom) and round-trip example

**Date:** 2026-10-25 (work done 2026-10-24 to 25)

### Changes

- Custom domain pele-animate.danielkimdev.com attached to the Pages project (CNAME in the danielkimdev.com zone); links in README, docs and AGENTS now use it.
- Site redesigned with the Hallmark Bloom theme: `site/src/tokens.css` + `base.css`, rules in `DESIGN.md`. Ranade from the Fontshare CSS API (the licence bars committing the files to a public repo), Geist Mono via Fontsource; Inter and JetBrains Mono removed. Light and dark; Shiki high-contrast themes.
- Home: Corridor hero with the live diagram on a generated grid; the diagram's Mermaid source in an editor panel (small in-page highlighter); the example is a five-step round trip, also used in getting-started, README, the skill and the playground default.
- Docs diagrams cycle five warm tones (`data-tone`, set in `live.ts`) and use a warm eight-colour `--pele-series-*` set; all colours are `:root` tokens.
- Playground: Colors is a collapsed `<details>`, the scene starts in the site colours, the examples `<select>` is styled.

### Status

`pnpm build` (site check) and `pnpm test` pass; sloplint 0 FAIL on the home page, 0 FAIL on the other routes at the last full sweep (waived 39b, 72, 77). Fresh-context finish review not run. Docs and playground not re-checked visually after the last changes. No npm release; next is 0.17.0.

---

## Analytics, consent and header (no release)

**Date:** 2026-10-25

### Changes

- Google Analytics 4 (`G-FVJH7Z0DFY`) behind a consent banner: `site/src/lib/Consent.svelte`, choice in `localStorage` (`pa-consent`), tag injected only after Accept and only on `pele-animate.danielkimdev.com`. Approach taken from doverunner-lab's `Consent.tsx` (its ADR 0026); no Lab identifiers copied.
- `/privacy/` page (GA, share links carry source in the URL and reach analytics, Fontshare fonts, Cloudflare, browser storage) with "Change cookie settings". Fontshare still loads before any choice; disclosed. Not legally reviewed.
- Header: two-row grid under 56rem (brand + theme button, then a horizontally scrolling nav), after the Lab; the old rule hiding links past the third is gone.

### Status

`pnpm build` passes. Banner flow (show, Accept loads tag, choice persists) tested with a temporary `localhost` host gate; Decline path, the live domain, GA Realtime and very narrow widths (< 23rem) not checked.

---

## Pele canary and Pele 1.10.0 (no release)

**Date:** 2026-10-25

### Changes

- `scripts/smoke-pele.mjs` (part of `pnpm test`) checks the Pele SVG hooks; `.github/workflows/canary.yml` runs `pnpm test` daily against latest Pele and opens a `pele-canary` issue on failure; Dependabot bumps `pele` weekly.
- Site and lockfile moved to Pele 1.10.0 (site range `^1.10.0`).
- Docs: compatibility page records the maintainer's answer on class names (obsidianmd/pele#78).
- Docs: Migrating page removed (no outside users of earlier versions; restore from git history when needed). `CHANGELOG.md` cleaned: repo/CI/docs-wording items and README/site-restyle bullets dropped from past entries, duplicate headings merged, 0.17.x compare links added. Log split rule added to `AGENTS.md`.

### Status

`pnpm test` and `pnpm build` pass on 1.10.0; home page checked in a browser.

---

## Site polish after v0.17.1 (no release)

**Date:** 2026-10-25

### Changes

- Homepage hero diagram no longer stretches on narrow screens; 404 page designed (`+error.svelte`).
- "View as Markdown" no longer goes to `.md/` (`data-sveltekit-reload`, `trailingSlash = 'never'` on the endpoint).
- Code blocks: copy button (Tabler `copy`/`copy-check`) and package-manager tabs for install blocks, added at runtime by the layout action `codecopy`; docs Markdown stays plain.
- "Open in playground" shares a row with the "Mermaid source" summary.

### Status

`pnpm build` passes; checked in a browser at desktop width (phone width not checked for tabs, copy, alignment).

---

## v0.17.1 — zoom vs step mode

**Date:** 2026-10-25

### Changes

- Fix: clicks on Pele's zoom buttons no longer enter step mode (`.pele-zoom` ignored by the container click handler).
- Decision: zoom is disabled in step mode. Controls hidden via CSS, zoom reset on enter, restored on exit. Reason: Pele's zoom owns ←/→/Esc when zoomed, step mode owns them too; Pele's +/- keys do not work in step mode anyway.
- `demo.html`: wide diagram in a 320px box with `zoom: true` for testing. Documented in `docs/step-order.md`.

### Status

`pnpm test` passes. Browser check by Daniel.

---

## v0.17.0 — remove replay and controls option

**Date:** 2026-10-25

### Changes

- Breaking: `replay()` and `watch(..., { controls: false })` removed; click always enters step mode. Migrating section added.
- Playground share links are plain URL-encoded (old base64url links no longer open).
- Cleanup from a ponytail audit: root PNG duplicates, empty `preset-doverunner.d.ts`, repeated slug regex in `build-tabler.mjs`.

### Status

`pnpm test` and `pnpm build` pass.

## v0.18.0 — looping step mode and autoplay

**Date:** 2026-10-25

### Changes

- Step mode's play button loops (`hold` on the last step) until paused or another control is used.
- `watch()` options `autoplay` (also `autoplay` in the `%% pa:` comment), `interval` (1200 ms) and `hold` (2400 ms); autoplay skips the scroll intro and is ignored under reduced motion.
- Home page: "Same diagram, four ways" comparison (vanilla Mermaid via on-demand `mermaid` dependency in `site/`).

### Status

`pnpm test` and `pnpm build` pass. Not yet published.

## Site: home comparison shows adaptive layout (no release)

**Date:** 2026-10-25

### Changes

- "Same diagram, four ways" first drew a top-to-bottom flow, so every renderer looked alike. Now the flow is `flowchart LR` in ~276px panels: Mermaid.js scales the fixed layout down (text hard to read), Pele flips it vertical at full size (checked on a scratch page first).
- Panels are equal height (grid stretch, `flex: 1` on the diagram box); plain Pele needs `--pele-bg` set for its edge-label boxes.
- Not checked: the 2-column and phone layouts (one panel per row, Pele may stay left to right there).
- 0.18.0 published to npm, tagged `v0.18.0` with a GitHub release; docs-starlight bumped to `^0.18.0` (`b0db58b`, pushed).

### Status

`pnpm build` and site check pass.

## README images match the home page (no release)

**Date:** 2026-10-26

### Changes

- Top `a3.gif` is the home page hero (autoplay step mode, 4 steps); the README source block and imports match it.
- Compare section: one four-case table (`c1.png` Mermaid.js, `c2.png` Pele, `c3.gif` autoplay, `c4.gif` autoplay + icons) of the home page's left-to-right flow in 276px panels, showing Mermaid scaling vs Pele re-laying out. Sequence comparison kept (re-rendered with Mermaid 12.2.0). Removed `a1.gif`, `m1.png`, `p1.png`.
- `examples/capture.sh`: the autoplay gifs are recorded live (`agent-browser record`), one loop is cut using marker squares the page flashes at each loop restart, and the cut is retimed to the nominal loop length (the recording's clock drifts ~10%). The webm is full range: read it with `scale=in_range=pc` or light panels clip to white.
- Not checked by eye: `c3.gif`, `a3.gif` and the regenerated sequence images.

### Status

`pnpm test` passes.

## Site follow-ups after 0.18.0 (no release)

**Date:** 2026-10-26

### Changes

- Home hero example replaced (was request / load balancer / cloud service): LR flow with icons, Mermaid code → Ordered steps → Illustrated scene → Reader follows along; pins `%% pa: 1=W 2=W>O 3=O>I 4=I>R`; the "You set the order" text matches. `docs/getting-started.md` and the README quickstart keep their own examples.
- "Where it fits" table gained a Layout column (Mermaid.js: fixed, scaled down; Pele and pele-animate: adapt to the container width). Phone width not checked.
- Plain-Pele comparison panel: edges use `--pele-line` (default near-black), so set it to the scene text colour; invisible arrows in dark mode before.
- Finding (no change): block diagram arrow length is Pele's block gap, `block.padding` from `%%{init}%%` (default 12 px, capped at 6 in compact mode); `{"block":{"padding":40}}` lengthens arrows. docs-starlight strips per-diagram init, so it would not carry over there.

### Status

`pnpm build` and site check pass; all pushed to `main` (deploys the site).

---

## v0.19.0 — Node 24 toolchain, release of the Korean site (GitHub release only)

**Date:** 2026-10-26

### Changes

- `.node-version` 24; CI (`ci.yml`, `canary.yml`) uses it, with `actions/checkout@v7`, `actions/setup-node@v7`, `pnpm/action-setup@v6`. `pnpm test` and `pnpm build` (site check, 42 pages) pass on Node 24.22.1; the Pages deploy on `286db03` succeeded. Trigger: Node2Shell (CVE-2026-111497); plan in basecamp `NODE24-MIGRATION.md`.
- Cut `v0.19.0` per the 0.x rule (the `[Unreleased]` block had Added items). **Not published to npm** on Daniel's call; npm `latest` stays 0.18.0, so consumers (docs-starlight on `^0.18.0`) are unaffected until it is published.

### Status

Pushed to `main`; tag and GitHub release `v0.19.0`.

## Site: SEO/AEO passes and agent-readiness (no release)

**Date:** 2026-10-31

Moved from HANDOFF.md. Everything below is on `origin/main` (push deploys production).

- 2026-10-31 (AEO docs pass, **pushed 14:21 KST per Daniel's approval**): per Draft.dev AEO/GEO playbook review — README got a TL;DR summary blockquote and a "which renderer for which job" comparison table (Mermaid.js / Pele / pele-animate), plus an inline FAQ section; `docs/faq.md` and `docs/ko/faq.md` expanded to 15 Q&As each (definition-first: "What is pele-animate?", autoplay, framework recipes, MIT, playground); site FAQ page now emits `FAQPage` JSON-LD parsed from the markdown (`+page.server.ts` `faqPairs`, rendered in `+page.svelte` head; works for EN and KO). `pnpm test` pass (0 problems), `vite build` + `check-site.mjs` green (42 pages, 0 problems); JSON-LD verified in `build/docs/faq/index.html` and `build/ko/docs/faq/index.html`. Committed as `70cb6d3`.
- 2026-10-31 (homepage AEO pass, **pushed 14:21 KST per Daniel's approval**): audit of the homepage found a stale claim ("supports flowcharts and sequence diagrams" — actual support is 12 types), no Organization/SoftwareApplication schema, and no FAQ block. Fixed: diagram-type list now matches docs (EN/KO); added a 4-question FAQ section at the page bottom (curated subset of docs/faq.md, EN/KO); `<svelte:head>` now emits a `@graph` JSON-LD with SoftwareApplication (MIT, price 0) + FAQPage. `vite build` + `check-site.mjs` green (42 pages, 0 problems); JSON-LD verified in `build/index.html` and `build/ko/index.html`. Committed as `b3ab580`; pushed together with the docs pass (`70cb6d3`) — deploys to pele-animate.danielkimdev.com via Cloudflare Pages.
- 2026-10-31 (agent-readiness via siteready 1.21.0): scanning the live site gave is-agentic 59 (F) / afdocs 85 (B); siteready had no SvelteKit fixer, so one was added there and run here. `site/scripts/agent-readiness.mjs` is wired as `postbuild` (`site/package.json`) and edits `site/build/` after the build: canonical link from og:url, hidden llms.txt pointer, `index.md` + `404.md` mirrors; the site's own llms.txt, `.md` files, robots.txt and JSON-LD are left alone. `functions/_middleware.js` (repo root, where `wrangler.toml` is) serves `Accept: text/markdown` with `Vary: Accept`. Local afdocs 85 -> 95 on a copy. `pnpm test` and `pnpm build` green. Open: the 20 hand-written `.md` mirrors use path-relative links (`./page.md`), fix where the site generates them; rescan the live site with `npx siteready <url>` after deploy.
- 2026-10-31 (small SEO/AEO fixes, pushed): 4 items from the re-audit — changelog page got a meta description (EN/KO); `/icons/` gallery title renamed to "Icon gallery · pele-animate" / "아이콘 갤러리" (was duplicating `/docs/icons/`); FAQ gained a share-links Q&A (EN + natural-Korean twin; FAQPage JSON-LD now 16 questions, verified in build output); TL;DR summary blocks added to `docs/getting-started.md` and `docs/how-it-works.md` (+ ko twins). Left untouched per instruction: `docs/compatibility.md:12` "Tested with 1.7/1.8/1.9" (needs Daniel's confirmation). `pnpm test` pass, `vite build` + `check-site.mjs` green (42 pages, 0 problems). Committed locally as `4e31d40`; push pending Daniel's approval (main = production deploy).

- 2026-11-01 (pele 1.12.0 + Pele canary, committed locally, push pending Daniel's approval): merged dependabot PR #1 (pele 1.10.0→1.12.0, lockfile-only) after checking the 1.11/1.12 release notes — no breaking changes, nothing pele-animate must reflect (new opt-in `monospace` option, sequence/treemap/block rendering fixes, full-opacity custom fills, percent-escapes in links). Extended `scripts/smoke-pele.mjs` (Pele canary): 2 fixtures/8 class hooks → 6 fixtures/22 hooks, now asserting every pele-* class `pele-animate.js` selects on in render() output (added sequence root/footer, timeline, gantt, journey, gitGraph fixtures); `.pele-zoom` excluded by design (mount()-only browser div, never in render() output). `docs/compatibility.md` "depends on" list rewritten per diagram type to match the code; the "Tested with 1.7/1.8/1.9" line left untouched per Daniel's 2026-10-31 instruction. `pnpm test` green on pele 1.12.0 (36 mermaid fences in 34 files, 0 problems; smoke 6 fixtures/22 hooks, 0 problems). Note: pnpm was missing after the VM swap — reinstalled pnpm@10.13.1 globally; first `pnpm install` hit an EPERM on `.modules.yaml` but the `node_modules/pele` symlink did update to 1.12.0 (verified via `require('pele/package.json').version`).

- 2026-11-08 (pele 1.13.0, PR #2 merged, pushed per Daniel's approval): dependabot PR #2 (pele 1.12.0→1.13.0, lockfile-only, pnpm-lock.yaml 10 lines) squash-merged (`31ae57c`; main = production deploy → Cloudflare Pages). Pele publishes no per-version release notes, so the canary was the verification: `pnpm test` on the PR branch passed on pele 1.13.0 (check-docs 36 fences/34 files, smoke 6 fixtures/22 class hooks, 0 problems). No code change needed.

## Site: .md noindex fix (no release)

**Date:** 2026-11-10

Same Search Console "duplicate without user-selected canonical" issue as danielkimdev.com: the 20 EN + 20 KO `.md` siblings linked from `llms.txt` duplicate the HTML docs pages and carry no canonical/robots signal (sitemap is clean, HTML-only; HTML pages get canonical via the `agent-readiness.mjs` postbuild). Fix (A안, mirroring danielkimdev.com): `site/static/_headers` `/*.md` block now sets `X-Robots-Tag: noindex` — agents keep reading the `.md` unchanged, Google drops them from the index. Also widens the old `/docs/*.md` rule, which did not match `/ko/docs/*.md`. Note: the `functions/_middleware.js` Accept-negotiated markdown responses at pretty URLs still carry no noindex — out of scope (Googlebot proper doesn't trigger that path; only AI-training UAs like Google-Extended do). `pnpm` binary was missing on this VM, so the underlying commands were run directly: `node scripts/check-docs.mjs && node scripts/smoke-pele.mjs` pass (36 fences/34 files, 6 fixtures/22 hooks, 0 problems), `vite build` + `check-site.mjs` green (42 pages, 0 problems), `build/_headers` verified to carry the rule. Committed locally as `a2b561c`; push pending Daniel's approval (main = production deploy → Cloudflare Pages).

## v0.19.1 — Code scanning fixes, first npm release since 0.18.0 (2026-11-12)

- 7 alerts (6 high, 1 medium): `js/polynomial-redos` in `pele-animate.js` (lines 12, 14, 108: `[ \t]*` instead of `\s*`, `(?<!\d)(\d+)\s*=\s*(\S+)`, `[^{}]*`), `js/incomplete-multi-character-sanitization` in `site/src/lib/server/docs.ts` (`stripTags` loops until stable, used by `slugify` and heading text), `js/incomplete-sanitization` in `site/scripts/agent-readiness.mjs` (backslash escaped before pipe), `actions/missing-workflow-permissions` in `ci.yml`.
- New `scripts/check-regex.mjs` (in `pnpm test`): checks behavior and that pathological input finishes in under 1.5 s. `pnpm test` and `pnpm build` pass. No version bump, no publish.
- Published `0.19.1` to npm (Daniel asked to publish; first publish since 0.18.0, so it also ships the 0.19.0 content, docs/ko included). Not `0.19.0`, because tag and GitHub release `v0.19.0` already point at the older commit. Tag `v0.19.1` pushed; no GitHub release created.

## Site: security bumps — @sveltejs/kit 3.1.1, adapter-static 4.0.1 (no release)

**Date:** 2026-11-15

### Changes

- Manual security bump (no Dependabot PR open): @sveltejs/kit ^3.1.0 → ^3.1.1 (lockfile resolves to 3.2.0) and @sveltejs/adapter-static ^4.0.0 → ^4.0.1 in `site/`; closes Dependabot alerts #3 (kit, medium) and #2 (adapter-static, medium). PR #3 squash-merged (`29f3bde`) per Daniel's approval; main = production deploy → Cloudflare Pages.
- deepmerge #1 (low) has no patched version, left open.

### Status

`pnpm test` green (check-docs 36 fences/34 files, smoke 6 fixtures/22 hooks, 0 problems); site build green (42 pages, 0 problems). No version bump, no publish.

## Site: security bump — dompurify 3.5.0 (no release)

**Date:** 2026-12-07

### Changes

- pnpm-workspace.yaml overrides `dompurify: 3.5.0` (transitive dep via mermaid ^12.2.0 in site); closes Dependabot alerts #5 (high, CVE-2026-144292) and #4 (medium, CVE-2026-140391). Commit `965bf06` pushed per Daniel's approval ("3.5.0으로 고정해서 패치해줘"); main = production deploy → Cloudflare Pages, site 200.
- deepmerge #1 (low) has no patched version, left open.

### Status

`pnpm test` green (check-docs 36 fences/34 files, smoke 6 fixtures/22 hooks, 0 problems); site build green (42 pages, 0 problems). No version bump, no publish. Notes: pnpm-workspace.yaml overrides must be top-level — the `pnpm:`-nested form is silently ignored by pnpm 10.13.1 (first attempt did nothing); the lockfile rewrite hit EPERM chown on gid 65534 (fix `chown 0:0 pnpm-lock.yaml`).
