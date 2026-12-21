# Adapter: TWoW (Tortoise core)

The second implementation of the module layer. It is **not at the 1.77 contract (nor at 1.62)**: what it carries is the earlier contract of the 2026-12-15 spec (loader with PE pre-load check, `module_api.def`, `MCM_CORE_FAMILY "tw-1.12"`). Read against branch `mcm-core-dev` (head `f6eff8e11`) and the lab branch `mcm-lab-seams` (head `7e27ec21e`); nothing here was rebuilt for this document. The revision of 2026-12-21 did not re-read these two branches (no TWoW checkout was at hand); the heads above and the TWoW column are as of the 1.62 text.

| item | TWoW | reference (vmangos, 1.77) |
|---|---|---|
| core family | `tw-1.12` | `vmangos-1.12` |
| module list | run-time directory scan | build time |
| export list | `cmake/module_api.def`, checked by the `module_api_check` build target | `src/mangosd/mcm_exports.def`, `gen_exports.py --check` |
| header statics | `INSTANTIATE_MODULE_SINGLETON_1` | explicit instantiation in the executable |
| data exports | `TW_CORE_DATA` | `DATA` lines + import-qualified headers |
| script command ids | own ids up to 199, `SCRIPT_COMMAND_DISABLED` 9999 | core ids below `SCRIPT_COMMAND_MAX`, same 9999 sentinel |
| condition ids | up to 118 | core ids |
| rows layer | in the core (event AI, script commands, conditions) | in a module, over `McmOverrideScriptCommand`, row translators and `McmRegisterWorldHooks` |
| lab seams | side table on `mcm/lab-seams`, ServerTrace present | `McmLab.h` + empty `McmSeams.h` |
| lab commands | `mod-lab` with `.debug clock`, `.debug timescale`, `.lab roll|pick|instance|victor|castfail|selector|loot|walk`, `.trace mark|on|off|status|state|scene|clear|at` | `mod-lab` with `.debug clock`, `.debug timescale`, `.lab roll|pick`, `.trace mark|status` |
| TWoW-only rules | aura shapeshift exit/lock, aura transform display, outdoor mount in instances: adapter text, not interface | n/a |

To reach 1.77 the TWoW core needs, in this order: the file-read gate and `McmModuleInfo` format 1 (B.2, B.6), the strict recipe of B.3 with its own class list where names differ, `OnMcmHook` + `McmWantHook` with ids 1..61 (an id the core cannot fire stays unfired; the module sees no call), the registries of D.6 it lacks, the append-only export generation (C.3), and the log lines of A.6. Until then a TWoW module and a vmangos module are not interchangeable, and the gate refuses across families anyway (`core_family`).
