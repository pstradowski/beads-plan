# meow-openspec-v2 runbook (draft)

Operator's guide for the v2 lifecycle formula. Differs from v1 in step order
(proposal+design together), adds the independent review, phase-bead compile,
self-containment lint, and the subagent dispatch protocol. The formula file:
`.beads/formulas/meow-openspec-v2.formula.toml`.

## Flow at a glance

```
idea ──▶ explore ──▶ draft-pd ──▶ independent-review ──▶ [GATE human: pd]
              ▲            (reopen draft-pd on FAIL, loop    │
              │             without human involvement)       │
              └──────────────────────────────────────────────┘ (human sends back)
                                                             ▼
                  draft-st ──▶ compile (phase beads) ──▶ self-containment-lint
                  ──▶ dispatch (subagents, feature branch)        ── no human gates ──
                  ──▶ verify (openspec --strict) ──▶ [GATE human: verify]
                  ──▶ archive ──▶ [GATE human: final]
```

Human gates (3): `pd-review`, `verify-review`, `archive-review`.
`pd-review` is the only gate before implementation; v2 earlier also gated
specs+tasks (`st-review`) and the molecule (`molecule-review`) — removed.

## Pouring

```sh
bd mol pour meow-openspec-v2 \
  --var change_dir=openspec/changes/my-change \
  --var change=my-change \
  --var branch=change/my-change
```

## The two "automagic" boundaries

1. **After the pd gate** — no more human attention needed until an
   operator-input bead appears or the verify gate fires. Specs/tasks,
   compile, lint and dispatch run back-to-back. Subagents surface needs
   via question beads (`bd create "Q: …" --labels human`). The
   independent review has already run before the gate, so the human reads
   one reviewed proposal + design.
2. **Verify gate** — human re-enters with evidence in hand, merges, and the
   archive runs on acknowledgement.

## Dispatch protocol (dispatch step)

Orchestrator (the pi session that poured the molecule):

1. `git checkout -b {{branch}}` — all artifacts and code live here.
2. Spawn executor subagent(s), **fresh context**, prompt exactly:
   > You are executing bead `<epic-id>` in `<repo>` on branch `{{branch}}`.
   > Workflow: `bd show <epic-id>` → `bd ready` → claim a ready child →
   > read its description fully → execute → run stated quality gates →
   > `bd close <id> --comment "<what you did, evidence>"`. Repeat until no
   > beads are ready. If a bead needs operator input, run
   > `bd create "Q: <question> (change <id>)" --labels human` (+ `bd dep <qid> --blocks <id>` only if it gates everything) and continue other ready
   > work. If a bead's stated facts drift from reality, stop that lane and
   > report. Never commit to main; never force-push.
   Add the bead ids it may claim (see "Model choice"), and tell it to leave
   the others alone.
3. Walk the dependency chain one subagent at a time by default; parallel lanes
   only when the molecule marks them independent.
4. Poll `bd ready`/notifications rather than sleep-loops; close the dispatch
   bead when all children are closed.

## Model choice

Compile puts exactly one `model:<alias>` label on every phase bead; dispatch
passes it to the subagent explicitly, because a subagent otherwise inherits
the orchestrator's model.

| Variable | Default | Work |
|---|---|---|
| `model_light` | `haiku` | mechanical: renames, moving text, simple config or docs edits |
| `model_standard` | `sonnet` | implementation with a clear spec and tests; also beads with no label |
| `model_heavy` | `opus` | shared formats, concurrency, risky migrations, security, production state; independent review and verify |

- The hardest task of a section decides its label. If only one task is harder,
  keep the lower label and have that task reviewed on the heavy model.
- Consecutive beads with the same label can go to one subagent; a different
  label starts a fresh one.
- Two failures of the same quality gate, or a needed design decision: hand the
  bead to a fresh subagent one model higher and update the label.
- Override when pouring, e.g. `--var model_standard=opus`.
- List by model: `bd list --label model:sonnet`.

## Self-containment checklist (lint step; the only review of compiled beads)

A bead is self-contained iff a fresh agent with repo access only (no session
history) can execute it. Audit each bead for:

1. Authoritative artifact paths (openspec dir, specs) named.
2. Copy-pasteable commands, including run-from directory and full flags.
3. Host facts inline: which machine, ssh alias, IPs, ports, service names,
   file paths. ("mini = this Mac", "ssh optiplex-5090" style.)
4. No orphan references — nothing the earlier beads did not create.
5. Concrete expected values (counts, IDs, ports) so drift is detectable.
6. Operator-manual steps explicitly marked + surfaced via question beads (`--labels human`).
7. Rollback/fallback stated wherever state moves or services restart.
8. Exactly one `model:<alias>` label with a one-line reason.

Patch gaps with `bd update <id> -d "<fixed description>"`; never leave
"context TBD" in a bead. Evidence from the 2026-09-06 audit: 4 of 6 beads
had gaps against this list (orphan sops template, unstated host identity,
unexplained token provenance, vague NAS/archive references).

## The ask protocol (question beads)

The mechanism verified against bd 1.2.2 (note: `bd human respond` is
broken there — "storage is nil" — use `bd close --comment`, identical
semantics):

```sh
# agent asks:
bd create "Q: <question> (change <id>)" --labels human \
  -d "Options: A) …, B) … . Recommended: <X> because <one line>."
# only if the answer gates further work:
bd dep <question-id> --blocks <phase-bead-id>

# operator (their queue: bd human list) answers:
bd close <question-id> --comment "<answer>"
```

Rules: options + recommendation always; batch ≤3 questions per bead;
keep working on unaffected parts while waiting; record answers in the
artifacts as provenance ("operator decision 2026-09-06: …").

## Why phase beads, not leaf molecules

v1's compile produced 4-deep nested micro-beads (`…3.1.1.1`). Operators
could not review the molecule, and micro-beads lacked per-task context.
v2 compiles **one bead per tasks.md section** with the section's tasks inline
and a strict dependency chain — the structure that worked for
infra-1tc (monitoring → 5090). Use `--granularity phase`. Leaf granularity
remains available for genuinely parallel sections, but every leaf must
still pass the self-containment checklist.

## Tool deltas needed

- None blocking. v2 is bd-only (formula + gates + hand-rolled compile).
- `bd reopen` used by the independent reviewer to loop drafting — worked on
  bd 1.2.2 during testing; the gate mechanism and pour were verified
  end-to-end in a throwaway DB on 2026-09-06.
- (Optional, later) a `compile` helper script for the bd-create hand-roll
  pattern — pure convenience, not a dependency.
- v1 smoke-test equivalent (`make test-formula`) has no v2 case yet.