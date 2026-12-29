# Changelog

All notable changes to Genesis are documented here. This project follows
semantic versioning; full notes for each release are on the
[GitHub releases page](https://github.com/amanvicky/Genesis-Business-Decoding-Engine/releases).

## Unreleased

## [1.14.1] - 2026-12-29

Maintenance release: no feature changes.

### Added
- Security policy, support guide, structured issue forms, pull request template,
  code of conduct, maintainer guide, citation file and code owners.
- Private vulnerability reporting enabled for secure disclosure.
- Dependabot weekly update checks for GitHub Actions, the Python backend and
  the frontend; first round of dependency updates merged after green CI
  (actions/checkout, actions/setup-python, httpx, pydantic, FastAPI, postcss,
  beautifulsoup4, pydantic-settings).

## [1.14.0] - 2026-11-12

The pure-research cut: Genesis is a research engine now, not a coach.

- **Verdict Protocol v2** — two research-only gates (problem signal, red-team fatals). The founder-market-fit quiz and the market-math gate died with their tabs; `protocol_version: 2` so old memos self-identify. A call...
- **Battle matrix** — drops the breakeven column; ties now break on compliance blockers. The winner stays a rule, never an LLM opinion.
- **Watch** — diffs 10 stable fields (legal name, registration no, registered office, registrar, tech stack, emails, socials, signal score, fatals, compliance blockers). Stored briefs keep their old snapshots; watch sim...
- **Advisor** — the raise/burn/customers handlers are gone; those questions route to the evidence-first default instead of inventing math.
- **Exports** — the ZIP carries the report only; the pricing tab keeps what the company actually charges (tiers, wayback history, packaging psychology).
- 451 offline tests green, strict TypeScript clean, production build clean. Live-verified on this machine: 13/13 decode in the new tab order, verdict v2 call, mixed idea-vs-URL battle.

Full notes: https://github.com/amanvicky/Genesis-Business-Decoding-Engine/releases/tag/v1.14.0

## [1.13.0] - 2026-11-11

Battle options can now be the incumbent itself.

- **Rival battles** — each battle slot accepts a raw idea, an existing company by name, or a rival's website URL. The honest question a founder actually has — *does the incumbent already out-position me, and where exact...
- URL slots pass the exact same SSRF gate URL mode uses (one shared validator, not a second opinion), decode in url mode with the brand as subject, and land in the vault as **watchable company briefs** — battle a rival...
- The matrix tags incumbent rows **`incumbent`**; when an incumbent wins, the verdict names what to differentiate — never "the idea is dead." That sentence only appears in mixed battles; three companies battling each ot...
- Legacy `ideas` payloads work unchanged.
- **Idea Battle** — 2–3 options decoded sequentially, scored on a deterministic matrix (signal score, verdict call, red-team fatals, breakeven customers, compliance blockers); winner is a rule, full ties resolve to PEND...
- **The `briefs/` vault** — every decode persists as JSON + markdown twin, 3 per subject.

Full notes: https://github.com/amanvicky/Genesis-Business-Decoding-Engine/releases/tag/v1.13.0

## [1.12.0] - 2026-11-11

Battle, vault, watch — the stored-state release.

- **Idea Battle** — a fourth input mode. Give it 2–3 raw ideas: they decode one after another (never parallel — one IP can't hammer the search engines) and land on a deterministic matrix — signal score, verdict call, re...
- **The `briefs/` vault** — every decode (battle or not) persists as JSON + a markdown twin, 3 kept per subject. Delete the folder to reset the whole history; nothing else stores it.
- **Reality Watch** — hit *watch this subject* after any company/URL decode and the brief re-decodes itself every 7 days: when the dashboard opens past the interval, the backend re-runs the pipeline headless, diffs ~12...
- **Strict thresholds on purpose** — the signal score must move 5+ points, breakeven 20%+, and a value merely appearing or vanishing (better scraping, or a fetch hiccup) stays silent. Engine noise never writes a memo.
- **Stability-gated before shipping** — Razorpay decoded twice the same day came back byte-identical on every watched field (CIN, registrar, domain date, tech/social sets, score, fatals, breakeven).
- 480 offline tests green. Zero new keys, zero new services — still fully local.

Full notes: https://github.com/amanvicky/Genesis-Business-Decoding-Engine/releases/tag/v1.12.0

## [1.11.0] - 2026-11-11

wayback fallback for the primary source:** when a company's site is down (or refuses automated reads), Genesis now reads its latest archived copy from the Wayback Machine — brand, meta layer, JSON-LD legal facts, tech fingerprints, emails, socials, and the about/legal/contact pages recovered from archive-rewritten links. Live proof while decoding rapidskill.in during an actual outage: the brand name, the registered office (Sri Nilayam, Moghalrajpuram, Vijayawada) and its "incorporated under the Companies Act" statement were all scraped from the archived legal pages, with the registry tab naming the snapshot as its source.

Full notes: https://github.com/amanvicky/Genesis-Business-Decoding-Engine/releases/tag/v1.11.0

## [1.10.0] - 2026-11-11

one paste, nothing else:** copy this line from the GitHub page, paste it into PowerShell once:

Full notes: https://github.com/amanvicky/Genesis-Business-Decoding-Engine/releases/tag/v1.10.0

## [1.9.0] - 2026-11-11

wider research lanes** (all keyless, all snippet-level with source links):

- LinkedIn posts and Medium/Substack essays, as the open web indexes them — professional complaints and long-form analysis now join the evidence pool every tab mines from
- GDELT global press: magazine and news coverage from hundreds of thousands of outlets worldwide, with its one-request-per-5-seconds rule enforced client-side
- the agent console now shows each lane honestly ("LinkedIn posts: 4 evidence rows" / "engines quiet this run — lane skipped")
- the availability probe cached "unavailable" for the whole backend lifetime, so starting Ollama after Genesis meant the AI stayed off until a restart — now it re-probes every 60s
- the configured model (llama3.2) may not be what you have pulled — any pulled model now works; Genesis picks yours automatically (health shows which)
- enrichment was rebuilt for real-world hardware: a tight evidence window + a mechanical bullets-only contract. On a CPU-only box that turned 3+ minutes per section into ~10 seconds, so a full decode sharpens most of th...

Full notes: https://github.com/amanvicky/Genesis-Business-Decoding-Engine/releases/tag/v1.9.0

## [1.8.1] - 2026-11-07

what was broken:** on a PC with no Python installed, the 1.8.0 installer's "run after setup" step opened the daily launcher, which just said `Python 3.10+ not found` and quit — the private Python install never started. 1.8.0 only ever worked on machines that already had Python.

Full notes: https://github.com/amanvicky/Genesis-Business-Decoding-Engine/releases/tag/v1.8.1

## [1.8.0] - 2026-11-07

new in 1.8.0

- standard windows installer wizard, installs into your user folder — no admin rights, no PATH changes, nothing outside its own directory
- first launch does the heavy lifting: checks python 3.10+ and node 18+, privately installs anything missing into the app folder, builds the dashboard, then opens it in its own window
- after that: start menu -> **Genesis**. uninstall from Apps & Features like any other app, or just delete the folder
- url mode: paste a company's website (razorpay.com, adp.com, zoho.com...) and genesis reads the site itself first — its own pages join the evidence pool every tab mines from
- tab 18 "public record": cin/gstin/vat/company numbers scraped from the company's own legal pages, the domain's rdap registration record, sec edgar registration fields, wikidata legal facts — with honest notes where re...
- red team moved to tab 19

Full notes: https://github.com/amanvicky/Genesis-Business-Decoding-Engine/releases/tag/v1.8.0

## [1.1.0] - 2026-11-02

Full changelog:** [CHANGELOG.md](https://github.com/amanvicky/Genesis-Business-Decoding-Engine/blob/main/CHANGELOG.md)

- **Adversarial Red-Team Simulator (Tab 13)** — an enterprise buyer, a skeptical VC, and a regulatory auditor cross-examine your generated playbook; fatal gaps must be answered or cut.
- **Multi-layer source triangulation** — subject identity anchored across Wikipedia, official-domain consensus, SEC EDGAR, and news RSS; acronym collisions (adPEAS vs ADP) filtered before analysis ever sees them.
- **Open financial filings** — real 10-K revenue history from the free SEC XBRL API, rendered as timeline milestones.
- **Feature Decompiler v2** — strict binary roadmap: build-now / later / do-not-build, each with a revisit gate.
- **16-state US payroll-engine matrix** + India Labour Codes, Gratuity/Bonus Acts, OIDAR-SaaS GST.
- **Interactive pricing sandbox** — live CAC/churn/margin editing with instant LTV:CAC, payback, breakeven.

Full notes: https://github.com/amanvicky/Genesis-Business-Decoding-Engine/releases/tag/v1.1.0
