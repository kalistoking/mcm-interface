# MCM interface

The module contract (MCM) between a game core and its C++ modules: how a module is identified, refused or loaded, what it may bind to, which hooks and registries it gets, and what is frozen. Core-neutral; no module is described here.

**Version described: MCM API 1.62** (`MCM_API_MAJOR 1`, `MCM_API_MINOR 62`, core family `vmangos-1.12`).
**Reference implementation:** the core repository `mcm-tortoise-vmangos-core`, branch `main`, commit `3bceeea68` (2026-12-17). Source of truth, in this order: the code (`src/game/Mcm/*.h`, `src/mangosd/DynamicModules.cpp`, `modules/ModulesLoader.cpp.in.cmake`, `modules/CMakeLists.txt`, `tools/mcm/`, `abi/`), then the core's `MCM-ADAPTER.md`. Where this text and the code disagree, the code wins; known disagreements are in `DIVERGENCES.md`.

## Documents

| file | content |
|---|---|
| `spec/A-module-contract.md` | what a module is, entry points, search path, order of events, log lines, unload |
| `spec/B-abi-gate.md` | `McmModuleInfo`, fingerprints, toolchain tag, the gate's decision table, version rule, limits |
| `spec/C-exports.md` | the host export list (`mcm_exports.def`), append-only rule, `gen_exports.py`, data symbols |
| `spec/D-hooks.md` | `OnMcmHook`, guarded hooks, the hook table 1..60, script families, capabilities, registries, module store |
| `spec/E-lab-seams-and-acceptance.md` | the lab seams (`McmLab.h`, `McmSeams.h`), acceptance checks |
| `spec/F-distribution.md` | what is shipped and how a module is built |
| `spec/G-stability.md` | frozen as 1.0, still moving, the six open decisions of the 2026-12-15 spec, decisions for the manager |
| `adapters/vmangos.md` | the vmangos 1.12 core (reference) |
| `adapters/twow.md` | the TWoW (Tortoise) core |
| `adapters/trinitycore.md` | TrinityCore (stub, later) |
| `DIVERGENCES.md` | the 2026-12-15 spec (API ~1.8) and the core's own documents against the code at 1.62 |

## Conventions

MUST / SHOULD / MAY as in RFC 2119. "Core" is the host executable and its libraries; "module" is one library built from `modules/<name>/`. Struct and function names are the reference implementation's; another core family keeps the names and the meaning and documents its differences in an adapter file.

## Inputs this replaces

`MCM-1288-SPEC.md` (chapters A-F, 2026-12-15, written against a 17-patch series, API ~1.8), `MCM-1288-SPEC-AB.md`, `MCM-1288-SPEC-CDE.md`, `MCM-1289-DISTRIBUTION.md`, `MC4-ABI-VERSIONING-ANALYSIS.md`, `MCM-REQUIREMENTS.md`. They stay where they are as history.
