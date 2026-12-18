# Divergences

The code of the reference core at 1.62 (`mcm-tortoise-vmangos-core` `3bceeea68`) wins in every row. `spec/` already follows the code.

## 1. The 2026-12-15 spec (`MCM-1288-SPEC.md`, API ~1.8) against the code

| # | old text | code at 1.62 |
|---|---|---|
| 1 | A.2: four exported functions `mcm_module_info`, `GetScriptModule`, `GetModulesBuildDirective`, `AddModulesScripts` | The identity is data (`mcm_module_info_blob` in section `.mcminfo`/`mcminfo`); the only required export is `AddModulesScripts`; `McmRegisterExtensions` is an optional second one; `GetScriptModule` / `GetModulesBuildDirective` are not looked up |
| 2 | A.2 / C.5: registration function `Addmod_probeScripts` (A.2) vs `AddFooBarScripts`, leading `mod-` dropped (C.5) | `Add<name with non-alphanumerics as _>Scripts`: `mod-lab` gives `Addmod_labScripts`; `mod-` is kept |
| 3 | A.3: first existing file decides, later candidates never tried | Only a pre-load refusal ends the search; a candidate the system loader cannot open falls through to the next one |
| 4 | A.4: one load step after world data | Two phases: early (`McmRegisterExtensions`, before condition/script tables) and script phase (`AddModulesScripts`, load line); seal after hook 1 |
| 5 | A.5: gate after `LoadLibrary`; ELF check not implemented | Gate runs on the file before the library is opened, on PE and ELF; ELF reader written, untested; import comparison Windows-only |
| 6 | A.6: four log lines | Adds `MCM module <n>: version <v>, API <a>.<b>.`, the static-CRT line, `missing required symbol`, `MCM hook 1: ...`, the seal line; refusal reasons start with the gate code |
| 7 | B.2: `struct_size` u32, read up to `min(sizes)`, fields appended | `struct_size` u16 and MUST equal the core's; layout change = `format_version` bump; `magic` and `format_version` added |
| 8 | B.2: `flags` bit `MCM_MODULE_MAP_LOCAL_STATE` | No bit defined; low byte informational, high byte must-understand (gate row 12) |
| 9 | B.2: `abi_loose` field; B.3/B.6: loose mismatch logged | No `abi_loose` field, no loose value at run time; the ABI line has no `loose=` |
| 10 | B.2: `required_caps` as NULL-terminated list of strings | `char[256]`, names each closed by `'\n'` |
| 11 | B.3: strict = 17 sizes + 2 offsets + major | Also the hook-family enum hash and name+size of 45 script families |
| 12 | B.5: tag without client build | Tag carries `-cb<SUPPORTED_CLIENT_BUILD>`; CRT part may be `-mdd` |
| 13 | B.6: ten checks, ending with loose and entry-point comparison | Thirteen rows (B.6), including bad-magic, bad-format, malformed, flags; no loose row, no entry-point comparison |
| 14 | B.8/A.6 "exact build mode not implemented"; header says `core_build` "read only when `Mcm.Module.ExactBuild = 1`" | Still not implemented; no code reads `Mcm.Module.ExactBuild` |
| 15 | C.1: vmangos export list about 6.1k | About 7.1k (7148 lines); append-only generation with pinned entries and `--check` |
| 16 | D.2: vmangos offers no capability | 15 capabilities (D.5) |
| 17 | D.3: per-family table open; 78 enumerators | `OnMcmHook` ids 1..60 (D.3); the four families have 13 + 39 + 12 + 6 = 70 enumerators |
| 18 | D.1: `OnMcmHook(id, args)` with modules answering | Hooks from id 16 are guarded by `McmWantHook`; out fields written through `const_cast` of `McmHookArgs const*` |
| 19 | D.1 rule: a new hook is never a new virtual | Minors 59 and 60 appended three virtuals to `SpellScript` / `AuraScript` |
| 20 | D.4: rows layer as module `mod-p5` with 47 inert features | Not part of the interface; the registries it needs are D.6 (row translators, target types, world hooks) |
| 21 | E.1: LabRoll / LabScale / LabClock / ServerTrace / `McmRegisterCommands` behind `McmSeams.h` | Lab seams are `McmLab.h` functions in the core (exported); `McmSeams.h` holds only the two observer macros; commands are registered by `mod-lab` as a `CommandScript`; ServerTrace is present since API 1.66 (`ServerTrace::ITraceSink`, E.6), no `McmRegisterCommands` |
| 22 | E.4 / F.3: `tools/mcm/upstream_series_gate.py` | Not in `tools/mcm/` |
| 23 | F: 17-patch series + `install.ps1` | The layer lives as commits on the core branch; no regenerated series at 1.62 |
| 24 | Open decision 2: "patch 14 minor 1, patch 15 minor 2" | Minor 62 |

## 2. The core's own documents against its code

| # | document says | code says |
|---|---|---|
| 1 | `MCM-ADAPTER.md` "Load decision" lists 9 refusals | `McmGateDecide` has 13 rows: also bad magic, bad format, malformed, must-understand flags |
| 2 | `MCM-ADAPTER.md` "Reserved block": last member of `WorldObject`, `Unit` and `Map` | Also `Creature`, `Player`, `GameObject` (six classes, `abi_layout.h` asserts and `McmReserved.h`) |
| 3 | `MCM-ADAPTER.md` "Hooks": `OnMcmHook(uint32 id, void* args)` | `OnMcmHook(uint32 id, McmHookArgs const* args)` (`ScriptMgr.h`) |
| 4 | `MCM-ADAPTER.md` "Additive and breaking": a new virtual in a reachable class is breaking | Minors 59 and 60 appended virtuals as minors |
| 5 | `McmModuleInfo.h`: `core_build` read when `Mcm.Module.ExactBuild = 1` | Nothing reads it |
| 6 | `McmStore.h` cites `MCM-ADAPTER.md` "Module data"; `McmModuleInfo.h` cites "ABI contract" | `MCM-ADAPTER.md` has neither heading ("Reserved block and store", "Identity is data...") |
| 7 | `tools/mcm/abi_diff.py`, `api_check_nm.py`: export list `cmake/module_api.def` | That file does not exist in this core; the list is `src/mangosd/mcm_exports.def` |
| 8 | `abi_diff.py`: default old-ref tag `mcm-api-1.0` | No such tag |
| 9 | `abi/` baseline "regenerate in every change that touches a reachable class" | Last regenerated at minor 51 (`d46ca3b53`) |
| 10 | `mod-lab.conf.dist`: `mod-lab.Enable` = 0 registers nothing | `mod-lab` never reads the key; it always registers its commands |
| 11 | `mod-lab` start-up line `[mod-lab] module loaded: .lab, .debug clock|timescale.` | The module also registers `.trace mark|status` |
| 12 | `mod-lab` README | The generic template text (replaced on branch `lab-readme`) |
