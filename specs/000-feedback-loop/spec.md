# Feature Specification: Feedback loop of work on lean-sage-port

**Feature Branch**: `000-feedback-loop`
**Created**: 2026-12-16
**Status**: Draft
**Input**: The shared constitution defaults in [dzackgarza/ai `spec-kit/workflows/README.md`](https://github.com/dzackgarza/ai/blob/main/spec-kit/workflows/README.md) require one specification per Spec Kit setup for the feedback loop of work on the repository: what the focused loop runs, its process bound, how each run records its timing, and the triage of a loop that gets slow. This repository's constitution ("Development and evidence") requires the tightest loop that can show a change is wrong (one file after each edit, the incremental local gate at each commit, a clean-machine run for the lock), Tier 1 feedback in seconds with repair past five minutes, and preserved test and computation logs with revision, environment, inputs, setup and nested timing. [AGENTS.md "Feedback loops"](../../AGENTS.md#feedback-loops) is the operational guide: the hot, warm and cold loops, the signs of a loop that is too long, and how to keep each loop tight. This specification records which command implements each obligation at the measured revision and which obligations are not yet met; it does not restate the AGENTS.md guidance.

## Current state (measured at 5a2715e)

| Loop | Command | What it runs | Bound |
|---|---|---|---|
| Setup | `just lean-setup` | package checkouts at their locked revisions under `~/.local/share/lean/mathlib-<rev>/packages`, `lake exe cache get` | none; once per lock |
| Hot | `just check-lean <file>` | `lake lean <file>`, which first rebuilds the changed modules the file imports | none stated; AGENTS.md says "seconds" |
| Hot (inventory) | `cd tools/inventory && uv run pytest -k <name>` | one inventory test | none stated |
| Warm (commit hook) | `just test-commit` | shared `lean.just test-commit` staged scan, then `just test`: `lake build`, three `runtime-quotient` probe comparisons, the shared no-sorry scan, `uv run --locked pytest -q` over `tools/inventory/tests` | none stated; AGENTS.md says "seconds when the lock is unchanged" |
| Push hook | `just test-push` | shared `lean.just test-push` scan | shared QC |
| Cold (CI) | `just test-ci` in `.github/workflows/ci.yml` | `lake exe cache get`, then `just test`, on pushes to `main` that change Lean, lock, inventory, `justfile` or the workflow | GitHub job limits |

The repository tracks 5 Lean files, all under `Probes/`. The inventory suite (`tools/inventory/tests/test_inventory.py`) ran 28 cases in 18.17 s here; `test_cython_parser_reads_sage_integer_source` failed because the pinned Sage `integer.pyx` that CI downloads to `~/gitclones/sage-dev-allopts-develop/` was absent. The Lean loops were not measured here (no prepared Mathlib cache). The last CI run is at 56bd0d7 (2026-11-21, success, 1 min 56 s); no Lean, lock or inventory file changed between 56bd0d7 and 5a2715e, so the path filter started no later run. No command writes a timing record.

## User Scenarios & Testing

### User Story 1 - Elaborate one file after each edit (Priority: P1)

**Acceptance Scenarios**:

1. **Given** a prepared lock and an edit to one Lean file, **When** the agent runs `just check-lean <file>`, **Then** the file elaborates or reports its errors within seconds, rebuilding only changed imports, and the elapsed time is recorded. *Current state: the command exists; no bound is enforced and no time is recorded (FR-001, FR-004).*

### User Story 2 - The commit gate stays incremental; CI shows the lock reproduces (Priority: P1)

**Acceptance Scenarios**:

1. **Given** an unchanged lock, **When** the commit hook runs `just test`, **Then** it rebuilds only changed modules and finishes in seconds. *Current state: the gate is incremental by construction; unmeasured here.*
2. **Given** a push that changes Lean, lock or inventory sources, **When** CI runs, **Then** `just test-ci` reproduces the lock on a clean machine and passes. *Current state: met at the last relevant revision.*

### User Story 3 - A slow loop gets measured and fixed (Priority: P2)

**Acceptance Scenarios**:

1. **Given** a loop that has grown toward minutes, **When** the agent triages it, **Then** earlier elapsed times of the same loop at known revisions, environments and inputs are available, and the measured costs and their multiplicative factors are recorded before and after the fix. *Current state: not met (FR-004).*

## Requirements

- **FR-001**: The hot loop MUST elaborate one named Lean file with `just check-lean <file>` and MUST NOT run the gate or fetch packages. Its cost MUST follow the edit, not the dependency set. *Current state: met for scope; no process bound is stated or enforced. The constitution sets five minutes as the Tier 1 repair threshold; this specification adds no tighter bound.*
- **FR-002**: Preparation MUST happen in `just lean-setup`, once per lock. *Current state: met for Lean packages and the Mathlib cache. `just test` runs `uv run --locked`, which synchronizes the inventory environment on first use, and `test-ci` runs `lake exe cache get` before the gate.*
- **FR-003**: The commit hook MUST run the incremental local gate (`just test`); the push hook MUST run the shared push scan; CI MUST run `just test-ci` on a clean machine for every push that changes a gated path. *Current state: met. Running the incremental build at commit is this repository's own rule (constitution "Development and evidence", AGENTS.md "Feedback loops", CONTRIBUTING LOOP001) and takes precedence here over the shared default that keeps builds out of checkpoint hooks.*
- **FR-004**: Every hot, warm and cold run MUST preserve its log and elapsed time with revision, environment, inputs, setup and nested costs, in a location named by this specification. *Current state: not met; no command records timing. The location of timing history in the repository versus outside Git is [dzackgarza/ai#84](https://github.com/dzackgarza/ai/issues/84).*
- **FR-005**: The inventory suite MUST be runnable in the hot loop one test at a time and MUST state its external inputs. *Current state: met for selection; the pinned Sage source that `test_cython_parser_reads_sage_integer_source` reads is provided only by the CI workflow step "Provide pinned Sage parser source", and no local recipe prepares it.*

## Success Criteria

- **SC-001**: After `just lean-setup`, `just check-lean` on a probe file returns within seconds on an unchanged lock.
- **SC-002**: `just test` on an unchanged lock finishes before a commit message is written (AGENTS.md "Feedback loops").
- **SC-003**: CI passes `just test-ci` on the default branch for every gated change.
- **SC-004**: The elapsed times of the last runs of each loop can be read for a given revision and lock.

## Assumptions

- AGENTS.md "Feedback loops" is the authoritative operational description of the loops; this specification maps it to commands, bounds and records.
- The five Lean files are probes; the loop costs will change as Lean product code arrives, and the measurements above apply to 5a2715e only.
