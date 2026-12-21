# Divergences

The code of the reference core at 1.77 (`mcm-tortoise-vmangos-core` `main`, `14de21df7`, 2026-12-21) wins in every row; every row was checked against it again for this version. `spec/` follows the code.

## 1. The 2026-12-15 spec (`MCM-1288-SPEC.md`, API ~1.8) against the code

| # | old text | code at 1.77 |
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
| 11 | B.3: strict = 17 sizes + 2 offsets + major | Also the hook-family enum hash and name+size of 43 script families (31 strict classes instead of 17 since the baseline corrections of minors 69-71) |
| 12 | B.5: tag without client build | Tag carries `-cb<SUPPORTED_CLIENT_BUILD>`; CRT part may be `-mdd` |
| 13 | B.6: ten checks, ending with loose and entry-point comparison | Thirteen rows (B.6), including bad-magic, bad-format, malformed, flags; no loose row, no entry-point comparison |
| 14 | B.8/A.6 "exact build mode not implemented"; header says `core_build` "read only when `Mcm.Module.ExactBuild = 1`" | Still not implemented; no code reads `Mcm.Module.ExactBuild` |
| 15 | C.1: vmangos export list about 6.1k | 7700 entries (7148 lines at 1.62, 131 `DATA`); append-only generation with pinned entries and `--check` |
| 16 | D.2: vmangos offers no capability | 16 capabilities (D.5; `ext.module-swap` came with 1.74) |
| 17 | D.3: per-family table open; 78 enumerators | `OnMcmHook` ids 1..61 (D.3); the four families have 13 + 41 + 12 + 6 = 72 enumerators |
| 18 | D.1: `OnMcmHook(id, args)` with modules answering | Hooks from id 16 are guarded by `McmWantHook`; out fields written through `const_cast` of `McmHookArgs const*` |
| 19 | D.1 rule: a new hook is never a new virtual | Minors 59 and 60 appended three virtuals to `SpellScript` / `AuraScript`, 72 two to `CreatureAI`, 73 one to `ZoneScript` (D.4); none since the tag |
| 20 | D.4: rows layer as module `mod-p5` with 47 inert features | Not part of the interface; the registries it needs are D.6 (row translators, target types, world hooks) |
| 21 | E.1: LabRoll / LabScale / LabClock / ServerTrace / `McmRegisterCommands` behind `McmSeams.h` | Lab seams are `McmLab.h` functions in the core (exported); `McmSeams.h` holds only the two observer macros; commands are registered by `mod-lab` as a `CommandScript`; ServerTrace is present since API 1.66 (`ServerTrace::ITraceSink`, E.6), no `McmRegisterCommands` |
| 22 | E.4 / F.3: `tools/mcm/upstream_series_gate.py` | Not in `tools/mcm/` |
| 23 | F: 17-patch series + `install.ps1` | The layer lives as commits on the core branch; no regenerated series |
| 24 | Open decision 2: "patch 14 minor 1, patch 15 minor 2" | Minor 77 (one minor per additive change) |

## 2. The core's own documents against its code

At 1.62 this part listed twelve rows. Nine are gone: the core's `MCM-ADAPTER.md` now lists 13 refusals (`McmGateCode`), names the six classes with a reserved block, gives `OnMcmHook(uint32 id, McmHookArgs const*)`, records the appended virtuals and the pre-freeze baseline corrections as exceptions, and no longer cites `cmake/module_api.def`; `McmModuleInfo.h` says `core_build` is read by no check; `McmStore.h` cites headings that exist; `abi_diff.py` names the tag `mcm-api-1.0`, which exists (2026-12-19), and `abi/` was regenerated at 1.73; `mod-lab` reads `mod-lab.Enable` and its README is the real one, the start-up line says `.lab, .trace, .debug clock|timescale`.

Open now:

| # | document says | code says |
|---|---|---|
| 1 | `MCM-ADAPTER.md` "Fingerprints and tag" (strict): "sizeof of 31 classes ... sizeof of 45 script families" | `MCM_SCRIPT_FAMILY_LIST` has **43** entries (the same at 1.62; this repository said 45 until now) |
| 2 | the `abi/` baseline rule "regenerate in every change that touches a reachable class" | holds, last regenerated at 1.73; 1.74-1.77 touched no reachable class layout, so nothing was dumped |
| 3 | the two documents of the TWoW core (adapters/twow.md) | not re-read against code for 1.77: no TWoW checkout was available for this revision |
