# Adapter: vmangos 1.12 (reference implementation)

Repository `mcm-tortoise-vmangos-core` (remote `upstream` = vmangos/core), branch `main`, at API 1.79 (`main` at `9c40aa944`, 2026-12-21; freeze tag `mcm-api-1.0` at API 1.73, commit `ac3682aa7`). Everything in `spec/` describes this core; this file lists only what is specific to it.

| item | value |
|---|---|
| `MCM_CORE_FAMILY` | `vmangos-1.12` |
| toolchain tag (lab build) | `msvc-v14x-x64-md-idl0-eluna0-cb5875-rel` |
| strict fingerprint | not recorded for 1.79 (it changed with the 14 added strict classes; read it from the `MCM ABI ... strict=` line of a build; `00484a11dc402631` was the 1.62 value) |
| module list | build time (`MCM_DYNAMIC_MODULES`), no directory scan |
| export list | `src/mangosd/mcm_exports.def`, 7701 entries (131 `DATA`), from `modules/mcm_export_classes.txt` (93 lines) and `modules/mcm_export_symbols.txt` (305 lines) |
| capabilities | 16 (D.5) |
| contract text in the core | `MCM-ADAPTER.md` (one paragraph per minor from 48 on), `tools/mcm/README.md` (exports) |
| lab module | `modules/mod-lab` (commands `.debug clock`, `.debug timescale`, `.lab roll`, `.lab pick`, `.lab castfail`, `.lab loot`, `.lab walk`, `.lab instance done`, `.lab bot on|off|show|roles` (since 1.79), `.trace on|off|status|mark|state|scene|clear|at`; instance-scoped knobs with a trailing `here` since 1.76; see its README) |
| observer seams | `McmSeams.h` empty; ServerTrace seam since 1.66 (E.6) |
| battleground types for modules | type and queue ids 4..7 (`MAX_BUILTIN_BATTLEGROUND_TYPE_ID` = 4); 8 level brackets since minor 47 |
| WorldSafeLocs | alias registries (minors 53, 55) for a data set that numbers `WorldSafeLocs.dbc` differently |

Per-minor history: minors 63-79 in `CHANGES.md` of this repository; minors 48-62 in the core's `MCM-ADAPTER.md`; minors 1-47 in the core's history only.

Tools in `tools/mcm/` of the core: `gen_exports.py`, `abi_dump.py`, `abi_diff.py` (baseline = the tag), `api_check_nm.py`, `abi_vtable_check.py` (virtuals of the strict classes against the vtable slots), `enum_compare.py` (named enum values against a reference tree), `module_drift.py` (modules against the reference fork, with an allow-list), `closure.py`, `map_hook_layout_check.py`.

Differences from the spec that are code facts of this core: `DIVERGENCES.md`, part 2.
