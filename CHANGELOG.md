# Changelog

All notable changes to **digital-product** are documented here.

The release procedure synchronizes `.codex-plugin/plugin.json`, this changelog, git tag
`v<version>`, and the matching GitHub Release. Runtime `SKILL.md` contains no version metadata.

## [Unreleased]

### Added
- Queue unreleased changes here.

## [0.4.0] — 2026-12-11

### Added
- No verdict before divergence. A raw idea, "is this worth building?" or "should I sell this?"
  enters at `product`'s new Explore job (`product/references/opportunity.md`), never at market
  sizing: Define now begins Explore → Validate (`lifecycle-map.md` entry points, minimal paths,
  handoff chain, failure modes). The composer relays no stop, keep-personal, or kill verdict on an
  idea until an Opportunity map with ≥3 shapes exists and the strongest reshape has failed too; a
  refuted claim is not a refuted idea, and a rival found is a data point. SKILL.md Jobs row and
  universal invariant; AGENTS.md invariant 10.
- Carry the vision verbatim. `LEDGER.md`'s Context block gains `Vision (verbatim)` — the founder's
  own words, recorded before any research is briefed — and the ledger gains `## Opportunity map`
  and `## Shapes considered` pointer sections (`artifact-convention.md`). The brief contract gains
  a `Vision:` line quoting it whole (`coordination.md`). AGENTS.md invariant 11.
- `coordination.md` "One merged intake": facts are asked once; steering questions that new
  findings raise in `product`'s Exploration interview are new questions, asked in waves between
  research stages, outside the two-round cap. A mode-3 idea-evaluation plan requests
  `orchestrate`'s need-mining, capability-matrix, and adjacent-segments lanes and pairs every
  fact-check (REFUTE) pass with an EXPAND pass.
- Dated ruling (2026-12-11): idea exploration — Explore, the Opportunity map and its shapes, the
  Exploration interview — is `product`'s; positioning as copy and demand stay `marketing`'s;
  experiments on a live funnel stay `growth`'s. Vocabulary law for "opportunity".
- Evals: activation, traversal, output, and compression-ablation cases for idea evaluation, the
  plan-file lanes, and exploration waves.

## [0.3.3] — 2026-11-22

### Changed
- The 2026-11-21 seam ruling for a live scene or heavy layer behind a page-load entrance follows
  scroll-animation 2.2.0's page lifecycle: the lifecycle owns "ready to animate" for the first load and
  every route change, the entrance phase restarts per visit, 3d reads it per visit with a timeout from
  the entrance's start, and the hero budget's one home is `lifecycle.md` "The hero budget"
  (scroll-animation 2.2.0, 3d 0.11.0, design 0.3.3).

## [0.3.2] — 2026-11-21

### Added
- Standing ownership split for a live scene or heavy layer behind a page-load entrance: the entrance
  and its DOM signal (`data-entrance`, `entrance:phase`) are scroll-animation's, the scene's prepare,
  reveal and run stages are 3d's (keyed off the signal, timeout from navigation start), costly starts
  queue on `settled` under scroll-animation's hero budget, and the busy hero's order is design's
  (design 0.3.2, scroll-animation 2.1.0, 3d 0.10.0).

## [0.3.1] — 2026-11-20

### Added
- Standing ownership split for scroll reveals, view transitions and scroll-driven 3D: content
  reveals by trigger (design), route-level view transitions are scroll-animation's and component
  state transitions frontend's, and scroll-animation pins feed the 3d conductor through
  render-bridge on one shared pin ruler (design 0.3.1, frontend 0.5.1, 3d 0.9.1).

## [0.3.0] — 2026-11-19

### Added
- Ask once, record once. `artifact-convention.md` gives `LEDGER.md` a `## Context` block: shared
  facts with source and confirmed/assumed status, pack-specific answers, and assumptions with owner
  and cost to reverse. Every pack reads it before asking. `coordination.md` adds "One merged
  intake": one round of at most four questions per stage group, merged from the first stage's packs;
  a pack in a run returns `needs-context` instead of asking. The brief and report contracts gain
  Context, `needs-context` and Assumptions lines. `seam-rulings.md` rules discovery and intake
  (2026-11-19): discovery is `product`'s; a pack's standalone context check covers only what no
  Context line does. SKILL.md workflow and invariant, AGENTS.md invariant 8, two output evals.
- Standing ownership split for UI motion: `design` owns motion intent, values and
  choreography; `frontend` owns component motion code (enter/exit, springs, gestures, layout and
  reorder animation); scroll-linked motion and page transitions stay with the standalone
  `scroll-animation` skill, 3D scenes and particles with `3d`.

## [0.2.0] — 2026-10-17

### Added
- `seam-rulings.md` standing split for voice agents (2026-10-17): `ai` voice cognition · `backend`
  transport · `marketing` outbound consent (`sales` cites) · `success` inbound support-line duties ·
  `operate` recording retention and cost · `quality` caller's-ear verification.
- `seam-rulings.md` standing ownership splits for agent products (2026-10-17): agent sandboxes
  (`ai` names · `backend` builds the adapter · `operate` runs the provider), memory forget (`ai`)
  vs corpus deletion (`data`), and agent-run events (`architecture` shape · `backend` serves ·
  `frontend` renders) — cited into the owning packs' current releases.
- `scripts/install-family`: one-command installation of the composer plus any subset of the 14
  specialists. Each pack installs from its own repository at its own HEAD — nothing is vendored,
  so every pack stays on its own release line. Lifecycle-shaped `--set` values (`all`, `core`,
  `build`, `improve`, `distribute`, per-stage names, or an explicit pack list) keep the installer
  honest about subtraction; `--target` covers the same 8 clients as `install.sh`, and `--ref`,
  `--dry-run`, and `--uninstall` round it out. Two methods: `skills` (default — registers with the
  ecosystem CLI so `update`/`remove` keep working) and `clone` (sparse checkout + each pack's own
  `install.sh`; faster and reaches all 8 targets, but the CLI records those installs as
  `Source: local` and refuses to update them — re-run the installer for those packs instead).
- `skills-lock.json`: project-scoped alternative — `npx skills experimental_install` restores all
  15 skills into a single repository's `.agents/skills/` instead of the user profile.

### Changed
- `SKILL.md` step 7 now names the family installer, but only for stage plans needing several
  missing packs — the single-pack command stays the default, since installing a pack no stage
  reaches is pure context cost.
- `scripts/check-sync` syntax-checks `scripts/install-family` when present (guarded, so the
  universal gate stays shared with the template).
- `site/index.html` names the standing ownership splits (agent sandboxes, memory forget vs corpus
  deletion, agent-run events, voice agents) beside vocabulary law and the graceful mis-route.
- README, `site/index.html`, `site/llms.txt`, and `docs/README.md` document the family install and
  the three update paths; `docs/README.md` ties "nothing is vendored" to ADR-0003, since vendoring
  the specialists here would make one repository's release the source of another's content.

### Removed
- `research/` — the `product` and `architecture` corpora moved to `product-skill/research/` and
  `architecture-skill/research/`, completing the convention started when the `ai` corpus moved to
  `ai-skill`. A pack's research belongs to that pack's repository; the composer keeps only the
  family-level docs under `docs/`. `AGENTS.md` records the rule.

## [0.1.0] — 2026-08-04

### Added
- Initial release: the `digital-product` composer — the 15th and capstone skill of the family,
  built after all 14 specialists shipped.
- Router `SKILL.md`: single-domain routing rule (one skill → route and stop), the family table
  (8 stages × 14 skills), and escalation-on-need coordination.
- `references/lifecycle-map.md`: stage order as default dependency (not mandate), entry-anywhere
  rules, minimal-path subtraction with worked examples, the artifact/handoff chain, lateral seams.
- `references/artifact-convention.md`: the `digital-product/` folder + thin `LEDGER.md` spec —
  the family-wide artifact home every pack's SKILL.md points at.
- `references/coordination.md`: three modes (in-context default · native subagents for
  verified-independent stages · plan-file handoff to `orchestrate`, user-opt-in), with the
  one-page brief and dense report contracts as the entire mode-2 machinery.
- `references/seam-rulings.md`: the family's registry — dated rulings (dunning → product,
  2026-08-03; growth-reads-trend / success-owns-NRR-definition, 2026-08-03), standing ownership
  splits, deliberately contested seams (renewal vs expansion close), vocabulary law, and known
  graceful mis-routes.
- Behavioral eval suites: activation (14), traversal (8), output (6), compression-ablation (3).
- Family packaging: `install.sh` (8 client targets), `.codex-plugin/plugin.json`,
  `scripts/` toolchain with the portability lint guard, `agents/openai.yaml`.

### Notes
- The description is 606 chars against the lint's 600-char target — accepted under the family's
  soft-ceiling ruling (several shipped siblings range 611–738); the routing facts earn the
  overage.

[0.3.1]: https://github.com/gabros20/digital-product-skill/releases/tag/v0.3.1
[0.3.0]: https://github.com/gabros20/digital-product-skill/releases/tag/v0.3.0
[0.2.0]: https://github.com/gabros20/digital-product-skill/releases/tag/v0.2.0
[0.1.0]: https://github.com/gabros20/digital-product-skill/releases/tag/v0.1.0
