# Coordination

Purpose: Run multi-skill work at the lowest coordination cost that fits — in one context by
default, with native subagents when stages are genuinely independent, and by handing a plan to
`orchestrate` when explicit multi-agent execution is wanted and installed.

Read when:
- A stage plan from [lifecycle-map](lifecycle-map.md) is about to execute and needs a mode.
- Independent stages could run concurrently and the host supports subagents.
- The user explicitly asks for multi-agent execution, or `orchestrate` is already in play.

Skip when:
- The work is a single skill's job → no coordination exists to select; just do it.
- The question is where artifacts land → [artifact-convention](artifact-convention.md).
- The question is orchestration strategy internals (staged vs parallel vs hierarchical, review
  gates, model routing) → that is `orchestrate`'s own reference library, not this file.

Inputs: the stage plan, the host's capabilities (can it spawn subagents at all), and whether
`orchestrate` is installed.

Produces: one merged intake recorded in the ledger's Context block, a mode decision recorded in the
ledger, and — in mode 2 — briefs and reports that follow the contracts below; in mode 3 — a plan
file `orchestrate` can consume.

## Contents

- Mode selection
- One merged intake
- Mode 1: in-context (default)
- Mode 2: native subagents
- Mode 3: hand the plan to orchestrate
- The two contracts
- Validation
- Failure modes

## Mode selection

Escalate only on demonstrated need, never on ceremony:

| Mode | Use when | Cost |
|---|---|---|
| 1. In-context | Default. Stages are sequential, or the whole job fits one session | Zero — reading packs in sequence |
| 2. Native subagents | ≥2 stages are independent (no shared files, no ordering), and the host has a subagent primitive | One brief + one report per stage |
| 3. `orchestrate` | The user explicitly asked for multi-agent execution, review gates, or parallel isolation — and `orchestrate` is installed | Its own; budgeted there |

Two hard rules: mode 3 is **opt-in by the user**, never inferred from task size; and this skill
never re-implements what mode 3 provides — no strategy presets, no review gates, no model routing,
no worktree isolation, no monitoring loops. If those are needed and `orchestrate` is absent, say
so and continue in mode 1 or 2.

## One merged intake

A family run asks the user once; packs never re-ask what another pack or the repo already
answered. Before the first stage, in every mode:

1. Read the ledger's Context block (create it per
   [artifact-convention](artifact-convention.md)), the repo, and the conversation.
2. Gather the context questions of each pack in the plan's first stage (each pack's "Standalone
   context check", read as its stage is entered; never preload later packs); drop those Context or
   the repo already answers; merge duplicates.
3. Ask once: one round of fact questions, at most four, highest leverage first, each with a
   recommended answer ("ok" accepts them all). A second round, also capped at four, is allowed only
   when an answer changed the direction (a different audience, platform or scope) and opened
   questions the first round could not have asked; never more than two. What goes unasked or
   unanswered becomes an `assumed` Context line with its basis, owner pack and cost to reverse;
   never block on it.
4. Record answers as `confirmed` Context lines; a later stage repeats steps 2–4 only for its own
   residue.

**The vision, verbatim.** For an idea, the founder's own words are stored whole as the Context
line `Vision (verbatim)` before any research is briefed, and every brief quotes that line in full.
A paraphrase is where the product's distinctive combination gets lost and the run ends up judging
its nearest commodity. Only the founder's own words replace it.

**Facts once, steering in waves.** "Ask once" binds facts. `product`'s Exploration interview
(`product/references/opportunity.md`) asks steering questions built from new findings (a gap, a
rival's blind spot, a candidate shape) in waves between research stages: new questions, not
re-asks, outside the two-round cap. The method is `product`'s; the composer puts each wave to
the user between stages and records the answers as Context lines or Decisions (a shape chosen,
parked, or dropped).

Inside a run a pack does not question the user. It reads Context, records new assumptions there,
and, when one answer truly blocks it, stops with `needs-context` and that one question for the
composer to batch into the next round. A pack that needs a confirmed fact changed raises the
conflict; it never overwrites the line.

## Mode 1: in-context (default)

The composer reads the family table (already in its SKILL.md), picks the stage, loads that one
pack's SKILL.md, does the stage's work in that pack's voice, lands artifacts per the convention,
appends the ledger, and moves to the next stage. Nothing else. This is the whole mechanism, and
for sequential lifecycle work it is strictly better than agents: full shared context, zero
handoff loss, zero dispatch overhead.

Context discipline is the only skill mode 1 requires: load one pack at a time, unload by simply
not re-reading, and lean on the ledger — not conversation memory — as state between stages.

## Mode 2: native subagents

For genuinely independent stages (the common case: Build peers after Shape has drawn the
contracts — `frontend` and `backend` against an agreed API contract; or post-release `marketing`
content and `operate` hardening). Dispatch each as one subagent with a **brief**, receive a
**report**, append the ledger. The contracts are below; they are the *only* machinery this mode
has, borrowed deliberately small from `orchestrate`'s practice:

- artifacts on disk are the interface — a subagent's report points at files, it does not carry
  the content;
- ledger-before-memory — the dispatching context appends the ledger as each report lands, so a
  dead session loses nothing.

Independence is the gate: if two stages share files or one consumes the other's decisions, they
were not independent — run them sequentially in mode 1 rather than inventing synchronization.

Two dispatch rules, borrowed with the contracts: **pin a model on every dispatch** (the brief's
Model line is not optional), and **never spawn a duplicate of a running stage-agent** — an agent
that looks stalled or finishes without reporting gets its disk output checked first, then one
nudge; a second agent on the same brief doubles the cost and races the first one's writes.

## Mode 3: hand the plan to orchestrate

When the user wants explicit multi-agent execution and `orchestrate` is installed, the composer's
entire job is to produce a good plan and get out of the way:

1. Write the plan as a file (in `digital-product/`, pointed from the ledger): the stages, per-stage
   briefs (contract below), artifact destinations, any ordering constraints, and a pointer to the
   ledger's Context block (`digital-product/LEDGER.md` `## Context`), filled by the merged intake
   before the hand-off, so no worker questions the user.
   For an idea-evaluation run ("is this worth building / selling?"), the plan also requests the
   **need-mining**, **capability-matrix**, and **adjacent-segments** research lanes, quotes
   `Vision (verbatim)` whole in every research brief, and pairs any fact-check (REFUTE) pass with
   an **EXPAND** pass over the same evidence whose output feeds synthesis. Running them is
   `orchestrate`'s; the plan only asks.
2. Invoke `orchestrate` with that plan file. A plan file is exactly its input grammar; strategy
   selection, review gates, and budgets are its decisions, configured by the user.
3. State split, permanently: `.orchestrate/` holds execution state (briefs-in-flight, worker
   reports, progress); `digital-product/` holds deliverables and the ledger. Orchestrate's workers
   land artifacts per the [artifact-convention](artifact-convention.md) — their briefs say so.
4. When the run completes, the composer reconciles: ledger updated from what is actually on disk
   (not from the run's summary), skipped/failed stages recorded honestly.

## The two contracts

**The brief** (one page, always):

```markdown
# Brief — <stage>: <one-line objective>
Pack: <skill to load and obey>
Context: digital-product/LEDGER.md ## Context — read first; do not question the user
Vision: <Context "Vision (verbatim)", quoted whole — never paraphrased; omit for stages that do
not shape what the product is>
Model: <explicitly pinned model/effort tier for this dispatch — an omitted model inherits an
unintended (often expensive) default; pin the cheapest tier the stage's difficulty honestly needs>
Inputs: <repo-relative paths + the specific upstream decisions that bind you>
Deliverables: <repo-relative paths to produce under digital-product/<pack>/ (and/or code paths)>
Constraints: <budgets, contracts, decisions you may not override>
Out of scope: <the adjacent work you must not absorb>
Report: dense, ≤1 page, contract below.
```

**The report** (dense, ≤1 page):

```markdown
# Report — <stage>
Outcome: <done | partial | blocked | needs-context: the one blocking question> — one sentence.
Artifacts: <path — one-line status> (one per line)
Decisions made: <one line each, flagged if any bent a constraint>
Assumptions: <new Context lines recorded, or "none">
Open: <what remains, what surprised, what the next stage must know>
```

No status theater between the two — a subagent works silently and reports once; the dispatcher
does not poll for narrative.

## Validation

- The user was asked at most one round of facts per stage group, and nothing the Context block
  already held; steering waves asked only what new findings raised.
- For an idea, every brief quotes `Vision (verbatim)` whole; a mode-3 idea-evaluation plan
  requests the three lanes and pairs every fact-check with an EXPAND pass.
- The chosen mode is recorded in the ledger with its one-line justification.
- Mode 2 dispatches only stages verified independent; shared-file stages run sequentially.
- Mode 3 was explicitly requested by the user, and the plan file names artifact destinations
  under `digital-product/`.
- After any mode's completion, the ledger matches the disk.

## Failure modes

- **Mode escalation by default** — reaching for subagents or orchestrate because the task feels
  big, not because stages are independent or the user asked. Mode 1 handles more than it appears
  to.
- **Re-implementing orchestrate small** — adding review gates, retries, or monitoring to mode 2
  turns this file into a worse copy of a skill that already exists; the ceiling of mode 2 is
  brief → report → ledger.
- **Reconciling from summaries** — after a mode-2 or mode-3 run, updating the ledger from reports
  without checking the disk records artifacts that may not exist. The disk is the truth.
- **Every pack runs its own intake** — the user answers the same "who is it for" four times. Merge
  the questions up front; a pack that still needs one returns `needs-context` instead of asking.
- **Briefs that inline upstream content** — a brief points at artifacts; pasting the PRD into
  every brief spends context and drifts from the source. The exception is the vision, quoted
  whole: paraphrased into its nearest commodity, it sends research to find only that.
- **A fact-check read as a verdict** — a REFUTE pass that kills a claim or finds a missed rival,
  relayed as "don't build" without its paired EXPAND pass. A refuted claim is not a refuted idea;
  a rival found is a positioning question (compete, integrate, or own where it fails).
