# Architecture: Lean Sage port: implemented source architecture

Inspected repository: `dzackgarza/lean-sage-port`. Source revision: [`49450d7248234384d3c9505e95ceff05dd343e64`](https://github.com/dzackgarza/lean-sage-port/tree/49450d7248234384d3c9505e95ceff05dd343e64). Inspection date: 2026-12-11.

The implemented tree contains a Python Sage-source inventory/coverage tool and small executable Lean/Hex arithmetic probes. Capability/reuse records and generated reports are inputs/outputs of that tool; they are not themselves implementations of a complete native Sage replacement.

Architecture is derived from Python/Lean definitions and manifests. Existing capability audits, worklog conclusions and architecture/specification prose were not used to infer implemented subsystems.

This is a source-derived account of the implemented system. The source links are immutable. The model describes code structure and configured behavior; no application build, external service, or workload was executed for this documentation change.

## Navigation

- [Canonical LikeC4 model](docs/architecture/model.c4)
- [Generated diagrams and model navigation](docs/architecture/README.md)
- [Native JSON model](docs/architecture/model.json)
- [Tracked source ownership census](docs/architecture/source-files.csv)

## Entrypoints and composition

sage-inventory is the Python console entrypoint; Probes is a Lean library and runtime-quotient is the separately declared executable. [tools/inventory/pyproject.toml](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/pyproject.toml); [lakefile.toml](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/lakefile.toml); [Probes/Main.lean](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/Probes/Main.lean)

## Subsystems and responsibilities

| Model element | Responsibility and owned state | Implementation |
| --- | --- | --- |
| `project.cli` — Inventory CLI | Cyclopts exposes index, coverage, category coverage/reconciliation, reconnaissance, capability evidence, remaining entities and dependency-graph commands. It renders summaries and reports validation failures. | [tools/inventory/src/sage_inventory/cli.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/cli.py) |
| `project.models` — Typed inventory contracts | Strict Pydantic models define source/baseline revision, entities/modules/manual placements/packages, capabilities/reuse/exclusions, worklog batches, coverage states and dependency graphs. These are data validation contracts. | [tools/inventory/src/sage_inventory/models.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/models.py) |
| `project.index` — Pinned checkout index orchestration | Checks the configured Sage indexed paths for uncommitted changes, reads version/HEAD, scans Python/Cython files in a ProcessPoolExecutor, resolves known imported modules, joins manual/package metadata and writes sorted JSONL, deterministic gzip entities and summary JSON. | [tools/inventory/src/sage_inventory/index.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/index.py) |
| `project.scan` — Python and Cython source extraction | Uses Python ast and Cython.Compiler parsers for classes/functions/methods, imports/cimports/lazy imports and source positions. Extracts docstring doctest/citation markers, detects selected engine imports and feature annotations, and deduplicates repeated entity definitions. | [tools/inventory/src/sage_inventory/scan.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/scan.py) |
| `project.manual` — Reference-manual placement parser | Traverses reStructuredText toctree entries and heading structure, assigning each documented module its first section placement with a visited-document guard. Manual placement is metadata; it does not bound the scanned source. | [tools/inventory/src/sage_inventory/manual.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/manual.py) |
| `project.packages` — Sage package metadata reader | Reads build/pkgs directory type/version/SPKG.rst information into package records, including license section and upstream URL. | [tools/inventory/src/sage_inventory/packages.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/packages.py) |
| `project.coverage` — Record selection and coverage classification | Loads TOML capabilities/exclusions/reuse/category/worklog inputs; shell-pattern selectors map records to indexed entities. Validates revision credit, exact credited module names, referenced IDs and nonempty selections, then computes state counts and remaining rows. These states describe supplied records, not independent proof of their correctness. | [tools/inventory/src/sage_inventory/coverage.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/coverage.py) |
| `project.categories` — Category inventory coverage | Selects public entities located in the manual categories section, joins explicit category/operation selectors and counts represented/provisional/catalogue-mapped/absent records and missing entities. | [tools/inventory/src/sage_inventory/categories.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/categories.py) |
| `project.reconciliation` — Category-to-research-role join | Reads research role CSV and category TOML, joins them to indexed public category entities and emits recorded/provisional/research-role-only/open-unmatched statuses. Unmatched entities remain open. | [tools/inventory/src/sage_inventory/category_reconciliation.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/category_reconciliation.py) |
| `project.evidence` — Capability source and oracle expansion | Expands selectors to entity IDs, source paths/lines, doctest counts, citations and imported engine markers. Reports broad/empty/overlapping selectors and required test-input metadata, then writes JSON. It does not execute those oracle inputs. | [tools/inventory/src/sage_inventory/evidence.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/evidence.py) |
| `project.reconnaissance` — Module/entity report materialization | Joins coverage classifications to modules, manual sections and importing sections; writes per-module JSON and deterministic compressed entity rows. | [tools/inventory/src/sage_inventory/reconnaissance.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/reconnaissance.py) |
| `project.graph` — Capability dependency graph | Resolves depends_on against declared capability IDs, rejects duplicates/unknowns, performs DFS cycle detection and assigns prerequisite levels and reverse dependents. Exports a typed dependency graph. | [tools/inventory/src/sage_inventory/graph.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/graph.py) |
| `project.records` — Inventory inputs and generated artifacts | Baseline paths and capability/reuse/category TOML records configure the tool. Index JSONL/gzip and coverage/evidence/graph/reconciliation reports are stored outputs. Their programmatically consumed fields are mapped through the typed readers; their historical conclusions are not imported into this architecture. | [tools/inventory/src/sage_inventory/models.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/models.py); [tools/inventory/src/sage_inventory/coverage.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/coverage.py) |
| `project.probes` — Lean/Hex executable probes | The small Lean library and executable test runtime-selected arithmetic constructions through external Hex and Mathlib. They do not import Sage or implement the indexed capability catalogue. | [Probes.lean](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/Probes.lean); [Probes/Main.lean](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/Probes/Main.lean) |
| `project.probes.generic` — Generic polynomial/matrix composition | Constructs a Hex dense polynomial over a supplied coefficient type, evaluates it, builds/squares a 2x2 matrix and selects an entry. Guard expressions instantiate multiple coefficient carriers. | [Probes/RuntimeGeneric.lean](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/Probes/RuntimeGeneric.lean); [Probes/Versions.lean](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/Probes/Versions.lean) |
| `project.probes.quotient` — Runtime quotient selection and interpretation probe | Checks prime/bounded characteristic and monic positive-degree modulus, constructs Hex quotient values, composes polynomial/matrix operations and compares selected map examples. Defines a Mathlib quotient interpretation separately; no theorem connecting all Hex operations to that interpretation is supplied here. | [Probes/RuntimeQuotient.lean](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/Probes/RuntimeQuotient.lean) |
| `project.probes.command` — Quotient command-line interface | Parses characteristic and comma-separated modulus/input coefficients, calls the runtime quotient probe and prints coefficients plus maps status with distinct invalid-domain/failure exit codes. | [Probes/Main.lean](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/Probes/Main.lean) |
| `project.engineering` — Package/environment and acceptance adapters | Lake pins Hex and matching Mathlib; Just prepares shared package directories per Mathlib revision, invokes builds/probes/shared no-sorry checks and inventory pytest. Python packaging exposes sage-inventory and declares parser/schema dependencies. These setup/build recipes were inspected, not executed for this documentation. | [lakefile.toml](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/lakefile.toml); [justfile](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/justfile); [tools/inventory/pyproject.toml](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/pyproject.toml) |
| `project.tests` — Inventory regression fixtures | Tests exercise source parsing, source revision checks, coverage, category joins, dependency graphs, evidence and report generation with local fixtures. | [tools/inventory/tests/test_inventory.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/tests/test_inventory.py) |
| `project.workflow` — Inherited development scaffolding | SpecKit shell/Python scripts and integration resources resolve repository/feature paths, check prerequisites and prepare templates. They are separate from inventory and arithmetic runtime. | [.specify/scripts/bash/common.sh](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/.specify/scripts/bash/common.sh) |

## Concrete execution and data flows

### Checkout to index

The baseline selects source/manual/package roots. Revision validation precedes parallel language-parser scans. Module/entity records are joined with manual/package metadata, sorted and written as JSONL/gzip plus a revision-bearing summary. [tools/inventory/src/sage_inventory/index.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/index.py); [tools/inventory/src/sage_inventory/scan.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/scan.py)

### Records to reports

Coverage joins indexed entity IDs, capability selectors, category records and revision-specific worklog credit. Category joins, source-evidence expansion, module/entity materialization and dependency graph derivation are distinct consumers with separate validation rules. Stored reports were not read as substitutes for inspecting these implementations. [tools/inventory/src/sage_inventory/coverage.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/coverage.py); [tools/inventory/src/sage_inventory/evidence.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/evidence.py); [tools/inventory/src/sage_inventory/graph.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/graph.py)

### Runtime arithmetic probe

The Lean executable parses numeric input, opens a dependent Hex quotient only after its checks, computes the shared polynomial/matrix composition and prints a coefficient representation with example map checks. The declared noncomputable Mathlib interpretation is a separate boundary, not evidence of a completed general port. [Probes/Main.lean](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/Probes/Main.lean); [Probes/RuntimeQuotient.lean](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/Probes/RuntimeQuotient.lean); [Probes/RuntimeGeneric.lean](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/Probes/RuntimeGeneric.lean)

## State, authorization, and process boundaries

The inventory owns filesystem reports and in-memory joins; Git owns revision identity, Python/Cython own parsing and Hex/Mathlib own arithmetic primitives. No web service or persistent database is implemented. [tools/inventory/src/sage_inventory/index.py](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/tools/inventory/src/sage_inventory/index.py); [lakefile.toml](https://github.com/dzackgarza/lean-sage-port/blob/49450d7248234384d3c9505e95ceff05dd343e64/lakefile.toml)

## External dependencies

| Boundary | Responsibility outside the repository | Interface |
| --- | --- | --- |
| Configured Sage source checkout | Supplies Python/Cython source, reference-manual toctrees and distribution package metadata. The inventory reads files and Git identity rather than running Sage computations. | Filesystem/Git |
| Python AST and Cython compiler parser | Owns language parsing and AST/node structure. | Python libraries |
| Hex and Mathlib | Supply executable polynomial/matrix/quotient operations and formal mathematical definitions. | Pinned Lean libraries |

## Source coverage and exclusions

The inspected Git tree contains **215 tracked paths**. The CSV assigns **149 implementation, configuration, build, or test paths** to one primary model element each. Cross-cutting calls and shared state appear as relationships in the model. A primary owner is an indexing decision; it is not a claim that the file has only one responsibility. The census is a coverage check, not a claim that every source line was semantically read.

| Classification | Tracked paths |
| --- | ---: |
| excluded | 54 |
| generated-data | 12 |
| implementation | 149 |

### Explicit exclusions

| Tracked path or prefix group | Count | Reason |
| --- | ---: | --- |
| `AGENTS.md` | 1 | Planning, reference and historical prose; not implementation evidence. |
| `CONTRIBUTING.md` | 1 | Planning, reference and historical prose; not implementation evidence. |
| `LICENSE` | 1 | Planning, reference and historical prose; not implementation evidence. |
| `README.md` | 1 | Planning, reference and historical prose; not implementation evidence. |
| `docs/` | 6 | Planning, reference and historical prose; not implementation evidence. |
| `inventory/` | 12 | Generated index/coverage/evidence data; producer/consumer code is mapped and historical findings were not used as architecture evidence. |
| `inventory/` | 1 | Planning, reference and historical prose; not implementation evidence. |
| `specs/` | 43 | Planning, reference and historical prose; not implementation evidence. |

All tracked paths were classified before exclusions were counted. Generated source used by the implementation remains in the CSV with a generated role; authored corpora and generated data records are represented by their producer/consumer subsystem rather than expanded into diagram nodes.

## Regenerating the views

The canonical artifact is `docs/architecture/model.c4`. LikeC4 1.61.1 creates the checked-in Markdown/Mermaid and JSON exports. Run from the repository root with Node.js 22.23.3 or newer:

```sh
npx --yes likec4@1.61.1 validate --max-warnings 0 docs/architecture
npx --yes likec4@1.61.1 export markdown docs/architecture
npx --yes likec4@1.61.1 export json --pretty --skip-layout -o docs/architecture/model.json docs/architecture
```

When implementation changes, update semantic responsibilities, source links and relationship evidence first; then regenerate both native exports and the source ownership census.
