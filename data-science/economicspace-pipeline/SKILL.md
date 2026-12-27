---
name: economicspace-pipeline
description: "Use on economicspace + sister repos (asteroid mining)."
version: v0.16.0
author: Hermes Agent (ported from starred-repo research)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [economicspace, asteroids, pipeline]
    related_skills: [astro-toolkit-selection, bit-identity-float-pipelines, pinned-data-contracts]
---

# economicspace: asteroid-mining profitability pipeline

## When to Use

- Any work in economicspace or the repositories split out of it (spacemission, spaceruns, spacesheet, spacecost, spacevalue, AsteroidCatalog): reading results, running stages, changing the model, reviewing a change
- Deciding which of those repositories a change belongs in
- Questions about its bit-identity release rules, data sources or known traps

## What This Skill Does

Says which repository owns what, how a change travels between them, and which mistakes have cost a day. economicspace (`~/OneDrive/Documents/GitHub/economicspace`, GitHub loggger101/economicspace) is now a thin pipeline of four stages; the substance of every stage lives in another repository, pinned to a release. Releases argue from **bit-identity**: exact float hashes of output CSVs, not tolerance.

Each repository's own `CLAUDE.md` is the authority for its traps, and wins over this skill. **Read-only default: never edit any of them unless explicitly asked.**

> **Freshness.** Written against economicspace `24fb4f1` (master v1.109.0), spacemission `v0.3.0`, spacevalue `v0.11.0`, spaceruns `v0.2.6` and spacesheet `v0.2.7`, on 2026-12-26. Versions, pins and results below are a snapshot of that day: re-read `modules/*.py` and README before quoting one. The three project references below were re-checked the same day. The pins, the stamps, the Rust engine and the list of repositories were re-read later that day at `493df98` (master v1.112.0), with spacemission `v0.6.0`, spaceruns `v0.3.1` and spacesheet `v0.3.0`.

## Routing (read before acting)

| Task | Read first |
|---|---|
| Any model-term change, "fixing" a result that looks wrong | spacemission's `CLAUDE.md` and `MODEL.md`, then `references/load-bearing-assumptions.md` |
| Before optimising anything / re-introducing a trap | spacemission's `CLAUDE.md` > Measured and declined, then `references/defect-classes-and-traps.md` |
| Strange behaviour: data sources, dirty tree, cross-host, entry points | `references/data-sources-environment-entrypoints.md` |
| Float-hash comparison discipline (generic) | skill `bit-identity-float-pipelines` |
| Pins, data contracts and releases (generic) | skill `pinned-data-contracts` |

## Which repository owns what

| repository | owns | change it there when |
|---|---|---|
| **economicspace** | the four stage adapters, `master.py`, the launchers and dashboard, **the current numbers** (README), the release history (`versions.md`) | the pipeline around the model changes, or a pin moves |
| **spacemission** | Stage 4: the model (`spacemission/calc.py`, with `settings.py` its config, `trajectory.py` the Delta-v, `cargo.py` what a load sells for), which inputs a run needs (`ready.py`), how the dashboard shows its settings (`dials.py`), the Rust engine (`rust/es_core`, with a version and releases of its own), `verify.py`, `MODEL.md` | anything Stage 4 computes, reads or offers as a setting changes |
| **spacevalue** | Stage 2's pricing (reference table, destinations, utility, demand, metal quotes), the `prices-*` releases and the code that installs one | a price, utility factor or market ceiling changes |
| **spacecost** | Stage 3's tables, the delivery chains and downleg (`spacecost.delivery`), the fuel quotes | a vehicle, propellant, burn or cost row changes |
| **AsteroidCatalog** | builds and publishes the Stage 1 catalog (`data-*` releases, whole and as the smaller pair Stage 1 installs) and the composition tables | a survey, a diameter rule or a taxonomy changes |
| **spaceruns** | full Stage 4 runs: `runs.py` starts, checks and records them; `history/` holds the campaigns before it | a full-catalog run is wanted, or an old campaign is read |
| **spacesheet** | one mission re-derived from the equations and held to its row; the tables frozen before master v1.59.0 (`frozen/`) | an equation changes, or an old cell is reproduced |
| **spaceview** | the dashboard's Results page, which also opens any results file by itself | how results are shown changes |
| **samebytes** | tree, host-parity, frame-comparison and docs checks, and the `.githooks/` | a shared check changes |
| **quietlaunch** | the windowless dashboard launcher | the launcher misbehaves |
| **starred-repos** | the audit of outside repos against the pipeline: findings F1 to F20, each with a probe | an outside library or dataset is proposed |
| **General_Research** | the sources behind the weakest numbers | a value needs a citation |

Not every one is cloned on every machine. Clone what is missing outside the synced folder.

Inside economicspace, one file is the authority for each thing:

| file | is the authority for |
|---|---|
| `README.md` | what it is, how to run and verify it, the **current** numbers |
| `versions.md` | every release in a line, full notes since master v1.101.0 |
| the tag `notes-v1.105.0` | every older note, every superseded number, and `LESSONS.md` (how each rule was learned) |
| `CITATIONS.md` | what each source obliges; never values (a value's source is on the row that carries it) |
| `CLAUDE.md` | how to edit safely |

Read an older note at its tag: `git grep -n WORD notes-v1.105.0 -- versions.md LESSONS.md`. A clone without tags needs `git fetch origin tag notes-v1.105.0` first. Neither file can be edited there; a correction goes in the release that finds it.

## How the four stages work now

Nothing is built. `modules/` is a package and `master.py` a hand-written shim that imports the four modules, holds `MasterConfig` and `run_full_pipeline`, and forwards every other `master.<name>`.

| stage | module | what it does | pin (2026-12-26) | stamp |
|---|---|---|---|---|
| 1 | `modules/catalog.py` | downloads a published catalog, checks every byte | `data-2026-12-03b` | 1.13.0 |
| 2 | `modules/mineral_value.py` | downloads published prices, installs one destination's table | `prices-2026-12-02c`, spacevalue `v0.11.0` | 1.25.0 |
| 3 | `modules/transportation.py` | adapter over spacecost, fuel priced from a recorded snapshot | spacecost `v0.24.0` | 1.32.0 |
| 4 | `modules/calc.py` | adapter over spacemission | spacemission `v0.6.0`, engine `1.0.0` | 1.51.0 |

- **`modules.calc` IS `spacemission.calc`**: the adapter puts the package's module in its own place in `sys.modules`, so a setting made through either name is the one the model reads. Never turn it into `import *`, which makes a second copy nothing reads.
- **Aliases on `master`**: `CATALOG_CONFIG`, `MINERAL_CONFIG`, `TRANSPORT_CONFIG`, `CALC_CONFIG`; `build_asteroid_catalog`, `validate_minerals`, `validate_transport`. A name two modules bind to different objects is refused (`master.CONFIG` raises): read it from the module.
- **`modules/_runtime.py` holds each package to its tag at import**: a stale one is reinstalled, and an editable, shadowed or non-git install is refused. So importing economicspace from another checkout can change the shared Python's packages, and a package under development belongs in a virtual environment of its own.
- **Stage 4 runs from Rust by default**, bit-identical to the Python. The engine is a ready-made file on a release of its own in spacemission, tagged `engine-X.Y.Z` (Windows and Linux on x86-64, Linux on arm64), checked against the sha256 in `requirements-rust.txt` and fetched the first time Stage 4 loads and when the engine moves; no machine needs a Rust toolchain unless it is another kind. `ECONOMICSPACE_RUST=0` forces Python, `=1` refuses to start without Rust. A harness that means Python must set `=0`. The model uses only the engine built from the Rust it names (a fingerprint, `es_core.SOURCE`), and `rust_engine` in a result's manifest says which one ran, or null for Python.
- **The catalog on disk is split** since master v1.109.0: `asteroid_catalog.csv` has the 36 columns that are read (490 MB, was 2.5 GB) and `catalog_composition.csv` what each class is made of, one row a class. They are joined when the model loads them (`calc.with_composition`), so a program that reads the CSV itself finds no `comp_*` columns but `comp_class`. `full_catalog=True` installs every column; which form is on disk shows from the columns (`ready.split`).
- **Never run Stage 1, 2 or 3 to test something else.** All three rebuild from pins, but each overwrites its CSVs, and Stage 2 installs ONE destination's table over whatever a baseline was measured on. Use `--stages 4`; if one must run, copy `asteroid_pipeline/*.csv` first.

## How a change travels

| change | steps |
|---|---|
| the model | baseline in spacemission, edit, `verify.py check`, spacesheet's `--check` on a row the branch wrote, release and tag, repin in economicspace with a master release, re-measure if a number moved |
| a price, utility or demand | spacevalue release, then a `prices-*` release, then `price_release` here. spacemission no longer needs spacevalue, so the two are repinned apart |
| a Stage 3 row | spacecost edit, contract bump if a value moved, tag, repin here. spacevalue (since 0.11.0) takes any spacecost that gives the freight costs its prices were built on, so only a row that moves those needs a spacevalue release beside it |
| the catalog | AsteroidCatalog publishes; `catalog_release` moves here. It is a model change for the population: report a paired median, never the best row |

- **A package's tag is typed once**, on its line in economicspace's `requirements.txt`: `modules/_runtime.py` reads it there and the documents name the file. `verify_docs.py` check 7 fails on a second copy. `requirements-rust.txt` names the engine's files with the checksums of its release's `SHA256SUMS`, and moves only when the engine does; check 7 holds it to `spacemission.ES_CORE_VERSION`.
- **A spacemission release that changed the Rust** publishes the engine first: raise es_core's version, run `python rust/es_core/source_id.py --write`, merge, push the tag `engine-X.Y.Z`, wait for its files (its CI takes about 15 minutes), then push `vX.Y.Z`. One that did not is `vX.Y.Z` alone, which builds nothing, and a one-line repin. Run `--write` after any merge that touches the Rust too: the fingerprint moves and git does not say so.
- **A name another repository reads is a contract.** Each package's `tests/test_consumer_contract.py` lists what its consumers reach; the names spacesheet and spaceruns read from economicspace are `WORKSHEET_READS` and `RUNS_READS` in `verify_docs.py`. Change the reader first.
- Adding a destination touches all of them in order: economicspace's CLAUDE.md > Adding a destination.

## Versions

- Each module's `pipeline_version` is stamped into every CSV it writes. **Changing any number a run produces means bumping it; a bump does not mean a number moved.** Comments, docstrings and console text are not output.
- **The model has three numbers**: `pipeline_version` (the stamp, 1.51.0), `spacemission.__version__` (the tag pinned here) and `ES_CORE_VERSION` (the Rust engine it uses). A release that moves no result leaves the first alone. Stages 1 to 3 inherit or check their upstream's data contract the same way.
- Read the MODULE, not just the number: mineral_value `1.7.1` is not calc `1.17.1`.
- CSVs stamped `1.0.6`, `1.1.4` or `1.3.6` are untrustworthy: two parallel copies of the project shipped different code under each.
- A release adds its note to `versions.md` in two places: Releases (what and the measurement) and Module changelogs (stamp, config fields, output columns). From calc 1.50.0 on, Stage 4's half is spacemission's `CHANGELOG.md`.
- **A table is only comparable with one flown on the same defaults.** spacemission's CLAUDE.md > Defaults that moved lists every flag and its old value. The one that bites most: every measurement up to the 20-cell campaign (August 2026) was a `charge_insurance=True` run.

## The destination trap (the classic error)

`delivery_destination` is set in TWO places that must agree: `MINERAL_CONFIG` decides what a kilogram SELLS for, `CALC_CONFIG` the architecture that PUTS it there. Disagreement prices cargo at a depot while paying to land it in Utah.

- `CALC_CONFIG` defaults to `earth_surface` while the table on disk is usually `cislunar`, so importing calc and calling it gives a mismatched run by default.
- `destination_check()` only prints `MISMATCH` to stdout, which a `grep` for result lines throws away. Two published figures were once wrong this way.
- `run_pipeline.py`'s `preflight()` and spacemission's `stage4.py` refuse a mismatch. In `master.py` set `MASTER_CONFIG.delivery_destination`, which writes both. Any other entry point calls `preflight()`, or sets the destination explicitly and keeps `MISMATCH` in its output filter.

Destinations (8): `earth_surface`, `leo`, `gto`, `geo`, `cislunar`, `lunar_surface`, `mars_orbit`, `mars_surface`. `mars_orbit` takes the base utility profile on purpose (the empty dict is the point); `geo`'s discounts are demand-side. Never write a conditional that names one destination: ask `DELIVERY_ARCHITECTURES`, which is asserted total.

## What it answers today

Snapshot of README > Results at calc 1.50.1 (full catalog, 2026-12-25). README is the authority.

- **Zero viable missions, anywhere.** That is the answer, not a regression. The ranking means "which target loses least".
- The configure-nothing cell (`cislunar`, concentrate, programme searched): **4.9030x** cost over revenue, 2018 DT on New Glenn with iodine Hall thrusters; 807,347 of 1,596,878 bodies evaluable, median body 33.57x.
- **`mars_surface` is the best case, 1.6042x**, then `lunar_surface` 2.79x, `mars_orbit` 4.61x, `cislunar` 4.90x, `geo` 6.99x, `gto` 9.42x, `leo` 17.56x. `earth_surface` (5,887x) sits at `max_fleet_ships` on every row, so it is not an optimum.
- Rank by `total_cost_usd / gross_value_usd`. There is no such column, and `df.iloc[0]` is not the winner (the file is sorted by `profit_usd`).
- Quote a population median before claiming the model changed: winners move far more than populations, and an unmoved winner proves nothing about the cell.

## Verifying

| you changed | run | where |
|---|---|---|
| a document, config field, launcher or printed number | `py verify_docs.py` (about a second) | economicspace |
| a pin, or anything in `modules/` | `py -m pytest tests`, plus `verify_stage1.py` or `verify_stage2.py` | economicspace |
| the model | `py verify.py baseline --tag X` on a clean tree BEFORE editing, then `check --tag X` | spacemission |
| a bound or a pruner | also `checks/bound_destinations.py` (a bound right at cislunar can be wrong elsewhere) | spacemission |
| any part ported to Rust | also the gate, `rust/es_core/gate/` | spacemission |
| an equation | `py verification_sheet.py --check` | spacesheet |

- `verify.py` runs bit-identity, each pruner on and off, serial against parallel, the mass ledger, never-worse, market ceilings and the bounds. It takes about 30 minutes; `--skip prune parallel` is the five-minute loop, and `invariants` needs no baseline. It reads the tables from the economicspace checkout beside it and never writes there.
- The Stage 2 recomputation, once its check 6, is economicspace's `verify_stage2.py`.
- **Green CI says nothing about a number**: the tables are gitignored, so no baseline exists there.
- **A check that cannot run must never say it passed**, and a new check is fed a wrong answer before its clean line is trusted.
- `stamp_check`, `schema_check` and `destination_check` are diagnostics that name the stale file and what it reverts. Read Stage 4's loader row counts after a Stage 3 change: a stale `propellants.csv` raises nothing.
- When a run is compared with another, strip both `pipeline_version` and `catalog_date`, read with `float_precision="round_trip"` (in the comparison only, never in Stage 4's loader), and print a hash **and** a column diff. `samebytes.frames` does all of it.

## Full runs

`spaceruns` runs them: describe one in `runs/<name>/run.toml`, then `py runs.py check`, `smoke`, `start`, `status`, `record`. `start` detaches from the console and resumes after a kill.

- **`campaign/cells/` in economicspace holds the only copy of every archive** (gitignored, tens of GB). Write there no other way. Most are online-only in OneDrive, so opening one downloads it: check the file's attributes first, and never open them all.
- Never edit `modules/`, `master.py` or a pin while a run is going: its next cell is held to one commit. Work from a second clone.
- **THE SAMPLING RULE**: a sample predicts full-catalog runtime, a ratio between two settings, or memory to no better than a factor of about 5, in either direction. Budget from a measured full run of the same cell (`MEASURED_CELL_SECONDS` and `MEASURED_DEST_SECONDS` in economicspace's `run_times.py`). For scale: the default cislunar cell took 2,052 s in Rust at calc 1.49.10, against 12,062 s in Python at master v1.40.0.
- Cap rows with `eval_row_cap` for interactive work. It is a stride sample across the belt, not the first N bodies.

## Known limitations (do not "fix" one-sided)

MODEL.md > What the model does not capture is the list. The ones that get "fixed" by mistake:

- **The outbound delta-v is optimistic**: a median 1.30 km/s below a Lambert optimum on 86% of bodies, while the plane change is overcharged. The two errors partly cancel, so correcting only the overcharge makes every inclination band worse (starred-repos F1, F4). F19 rules out the oracle's two-body error as the cause.
- **Most taxonomies are guessed from albedo**, and a guess is right about half the time (F2, F11). Composition is a distribution reported as a point.
- **The in-space utility factors are judgements** with nothing to calibrate them. Treat them as a dial, and only ever turn it down.
- **The return structure (0.15 of the cargo) is the softest number the result rests on.** It, the refinery output and the sintering energy were weighed against published figures and kept by the owner on 2026-12-21 and 22: a closed decision.

## Config, docs and console discipline

- Edit a dataclass field's default, never the instance. **The comment block directly above a field is its dashboard help**: a block explains only the field under it, and a trailing comment cannot continue on the next line.
- When a number changes, grep for the superseded CLAIM as well as the digits, in docs, comments, `--help` text and banners.
- Name a list; do not state its length unless a check holds the count. A rotting number is fixed by a checker or a deletion.
- **Every printed string is ASCII** (Windows cp1252 stdout crashes on anything else). Comments, docstrings and data strings keep their characters.
- `lineterminator="\r\n"` is pinned in every CSV writer because every recorded hash is a hash of CRLF. Never "clean it up".
- A measurement lives in README or `versions.md`, never in CLAUDE.md. When `versions.md` passes 250 KB, tag and cut it again.

## Citations that travel with any publication

economicspace's `CITATIONS.md` is the authority. Two sources require citation as a condition of use: **IMCCE SsODNet/ssoBFT** (Berthier et al. 2023) and **NEOWISE Diameters & Albedos V2.0** (Mainzer et al. 2019, doi:10.26033/18S3-2Z54). One is **non-commercial**: since `data-2026-12-03` the catalog is built with ESA Gaia DR4 values (CC BY-NC 3.0 IGO), and so does what is derived from them. Any figure is a figure ON A DATE: quote `pipeline_version`, `catalog_date` and the commit in `profitability_catalog.manifest.json`.

## Open candidates (surveyed 2026-09, re-read 2026-12-24)

starred-repos has since measured several of these; read its README table first. None may touch a committed float: a library that changes one is a regression, not a cross-check. Per-library notes: `orbital-mechanics-data/references/economicspace-library-landscape.md`. Source details: `references/dv-oracles-and-economics-sources.md`.

| candidate | where it stands |
|---|---|
| NHATS rank cross-check | **done** (F6, F10, F20; `probe_nhats.py`). `scripts/nhats_rank_crosscheck.py` here is the standalone version |
| Orbit-quality error bars | **measured** (F14, F15): uncertainty barely moves delta-v, it moves where the body is. The model has no gate on orbit quality |
| Numerical check of the delta-v error | **done** (F19, F20) |
| A best case per possible class | **done**: spacemission's `checks/composition_range.py` |
| Spin limit on what can be dug | **shipped opt-in**: `model_spin_limit`, off by default (F13) |
| Branch-and-bound on the objective | **shipped** in calc 1.41.0 and 1.42.0, held by `verify.py` check 8 |
| Soft-number audits (CSIS launch costs, lunar geochemistry, meteorite fractions) | ongoing in General_Research, through revision candidates |
| Nesvorny families as a composition prior; SDSS classes per body | open; both would land in AsteroidCatalog |
| pymc layer on `comp_*` and prices | open. NUTS for a few global constants, ADVI for per-body fractions; never NUTS per body |
| Fleet allocation as a MIQP (`optimization-modeling-pyomo`) | open, a one-off study |
| z3 proofs of harness invariants | open: `preflight()` over every destination pair, the mass ledger over the config space |
| A time limit on each `verify.py` check | open: a hang still reads as slowness |
| Headless `ui.py` tests (Streamlit's `AppTest`) | open |
| A fixed high-inclination body in every regression sample | open: best-case cells never exercise the rows where F1 and F4 are largest |

## Pre-flight checklist

1. Which repository owns this? (the table above)
2. Is the clone current with its remote? Confirm any "modified" file with `git diff`; a `*-DESKTOP-*` file is a sync-conflict copy, usually the newer side.
3. `py tree_check.py`: the disk holds what git says. Every harness runs it first.
4. Destination set explicitly and matching the table on disk (`MISMATCH` absent from stdout).
5. Baseline taken BEFORE the edit, `verify.py check` after, both in spacemission.
6. No Stage 1, 2 or 3 run since the baseline.
7. `py verify_docs.py` after touching a doc, config field, pin or printed number; `git show --stat` after every commit (a synced folder can revert a file silently).

## References

- `references/load-bearing-assumptions.md` - model terms that look wrong but are deliberate, with the reasoning; read before "fixing" any result.
- `references/defect-classes-and-traps.md` - the recurring failure shapes, the bit-identity refusals, code traps, cache rules.
- `references/data-sources-environment-entrypoints.md` - the four stages' pins, the synced working copy (`tree_check.py`, silent reverts), cross-host notes, entry points.
- `references/yfinance-live-behaviour.md` - yfinance as the quote recorders call it (run live 2026-10-05). No economicspace stage calls it.
- `references/dv-oracles-and-economics-sources.md` - external delta-v oracles (NHATS, Asterank's two modes) and the soft-assumption data sources with exact fetch specs.
- `references/low-thrust-screening-prospector.md` - Karmanplus/prospector's method: tiered solvers, "screen errors must point low, never cull", the Edelbaum bracket. starred-repos F10 has since measured it against the shipped estimator.
