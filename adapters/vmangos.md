# Adapter: vmangos 1.12 (reference implementation)

Repository `mcm-tortoise-vmangos-core` (remote `upstream` = vmangos/core), branch `main`, at API 1.62 (`3bceeea68`). Everything in `spec/` describes this core; this file lists only what is specific to it.

| item | value |
|---|---|
| `MCM_CORE_FAMILY` | `vmangos-1.12` |
| toolchain tag (lab build) | `msvc-v14x-x64-md-idl0-eluna0-cb5875-rel` |
| strict fingerprint (lab build, 1.62) | `00484a11dc402631` (ABI line of the accept server, 2026-12-17) |
| module list | build time (`MCM_DYNAMIC_MODULES`), no directory scan |
| export list | `src/mangosd/mcm_exports.def`, ~7.1k entries, from `modules/mcm_export_classes.txt` (79 lines) and `modules/mcm_export_symbols.txt` (69 lines) |
| capabilities | 15 (D.5) |
| contract text in the core | `MCM-ADAPTER.md` (one paragraph per minor from 48 on), `tools/mcm/README.md` (exports) |
| lab module | `modules/mod-lab` (commands `.debug clock`, `.debug timescale`, `.lab roll`, `.lab pick`, `.trace on|off|status|mark|state|scene|clear|at`; see its README) |
| observer seams | `McmSeams.h` empty; ServerTrace seam since 1.66 (E.6) |
| battleground types for modules | type and queue ids 4..7 (`MAX_BUILTIN_BATTLEGROUND_TYPE_ID` = 4); 8 level brackets since minor 47 |
| WorldSafeLocs | alias registries (minors 53, 55) for a data set that numbers `WorldSafeLocs.dbc` differently |

Per-minor history: the core's `MCM-ADAPTER.md`, sections "Experience (minor 48)" to "Export list regenerated (minor 62)". Minors 1-47 are recorded in the core's history only.

Differences from the spec that are code facts of this core: `DIVERGENCES.md`, part 2.
