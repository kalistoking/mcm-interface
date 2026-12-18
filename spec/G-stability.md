# G. Stability

State at API 1.62 (reference core `3bceeea68`). "Frozen" = changing it is a major change (every module rebuilt) or breaks the acceptance checks; "moving" = expected to change within major 1, or not yet settled.

## G.1 Frozen as 1.0
1. `McmModuleInfo` format 1: field order and sizes (B.2), magic `MCMINFO`, section names `.mcminfo` / `mcminfo`, symbol `mcm_module_info_blob`, `'\n'`-separated `required_caps`, flag byte split (low informational, high must-understand).
2. The gate: `McmGateDecide` rows 1-13 in this order, their codes and meanings (B.6); a refusal is never a warning; no module code before the verdict; `api_minor_built` below the core minor loads.
3. The strict fingerprint recipe: the 17 strict classes in order, the two reserved-block offsets, the hook-family enum hash, the 45 script families in order, `MCM_API_MAJOR` (B.3). The loose list as the offline-only list.
4. `MCM_RESERVED_BLOCK` (4 x u64 + 1 pointer, last member) in `WorldObject`, `Unit`, `Creature`, `Player`, `GameObject`, `Map`.
5. The toolchain tag composition (B.5).
6. The four script hook families as generated from `WorldHooks.inc` (13), `PlayerHooks.inc` (39), `UnitHooks.inc` (12), `ServerHooks.inc` (6), and the 45 script family classes' virtuals as they are at 1.62.
7. `ScriptObject::OnMcmHook(uint32, McmHookArgs const*)`, `McmHookArgs {size, id}`, `McmWantHook`, `MCM_HOOK_WANT_LIMIT` 256, the guard rule (id >= 16), "0 / unchanged = core default".
8. Hook ids 1..60: number, name, struct, and every existing field's offset and meaning (D.3). Id 14 stays reserved.
9. Entry points `AddModulesScripts`, `McmRegisterExtensions`, the `Add<id>Scripts` naming (A.2), the two-phase load order and the seal after hook 1 (A.4).
10. Registry rules: command and condition base 1000, target type base 128, override below 1000, first registration wins, sealed after start; the signatures in `McmExtensions.h` (D.6).
11. The module store API and its ownership rule (D.7).
12. The export list as a set: every entry present at 1.62 (append-only, C.3), the two-list generation and `--check`.
13. The 15 capability names (D.5).
14. The lab seam functions of `McmLab.h` and the two macros of `McmSeams.h`, with their release defaults (E.1).
15. The log lines of A.6 (acceptance checks read them).

## G.2 Still moving
1. **New minors**: hook ids 61+, export entries, capabilities, registries. Additive by rule.
2. **Appended script virtuals** (D.4, minors 59 and 60) broke the "no new virtual" rule; a module built before 59 that derives from `SpellScript` / `AuraScript` must be rebuilt, and the gate does not see it (sizes unchanged). Decision M2.
3. **Const args, written out fields**: `OnMcmHook` takes `McmHookArgs const*`, modules write out fields through `const_cast`. Decision M3.
4. **Offline gate blind to exports**: `abi_diff.py` and `api_check_nm.py` read `cmake/module_api.def` (the TWoW path); the reference core's list is `src/mangosd/mcm_exports.def`, so export removals are not classified. No tag `mcm-api-1.0` exists (the default old-ref of `abi_diff.py`). Decision M4.
5. **Stale layout baseline**: `abi/` was last regenerated at minor 51 (`d46ca3b53`); minors 52-62 touched hook structs, `REACTIVE_ROGUE_DODGE`, and script virtuals. Re-dump needed before a freeze (M4).
6. **Hook ids outside every fingerprint**: `McmHookId` is neither in the strict hash nor in `abi/enums.txt`; append-only only by review.
7. **Must-understand flags**: none defined (the earlier `MCM_MODULE_MAP_LOCAL_STATE` idea is gone).
8. **Exact-build mode**: `core_build` is filled but not read; `McmModuleInfo.h` mentions `Mcm.Module.ExactBuild = 1`, which no code reads.
9. **Linux/ELF**: reader written, untested; no ELF import comparison; static-mode (`MODULES=static`) boot not proven by these documents.
10. **Thread rule** (store access on the owning map's thread; no mutable global state assumed single-threaded): documented, not enforced.
11. **Game-specific names in the core surface**: hook 14 (`PLAYER_HARDCORE_STATUS`, reserved), `McmHookCharDelete::hardcore_status` (always 0), `CF_IGNORE_HARDCORE_TARGETS` in hook 24 stage 4. Renaming is major. Decision M5.
12. **Enum end markers**: minor 51 moved `TOTAL_AURAS` (193 to 196); `abi_diff.py` classifies a changed value as MAJOR, the core took it as minor (only the end marker moved). Same class: `MAX_BATTLEGROUND_BRACKETS` 8 at minor 47 resized non-strict arrays.
13. **Sentinel inside the MCM range**: `SCRIPT_COMMAND_DISABLED = 9999` (both cores) lies in the 1000+ command range; `McmRegisterScriptCommand` does not refuse 9999. Decision M6.
14. **TWoW adapter** is not at 1.62 (adapters/twow.md).
15. **Lab module config**: `mod-lab.Enable` is in `mod-lab.conf.dist` but the module does not read it. Decision M7.

## G.3 The six open decisions of the 2026-12-15 spec

| # | question (2026-12-15) | answer at 1.62 | status |
|---|---|---|---|
| 1 | Unify the vmangos load line with the TWoW form | The reference core prints `Loaded dynamic module <name> from <path>.` and, since the gate reads the file, an extra `MCM module <name>: version <v>, API <maj>.<min>.`; refusals carry the gate code. The proposed `Loaded dynamic module <name> (API ...)` form was never built | **for the manager** (D1 below) |
| 2 | `MCM_API_MINOR` steps; 37 TWoW lab exports need a bump | Answered by the code: one minor per additive change, 1 to 62; the lab seams of the reference core are exported (`McmLab*`, 12 entries in `mcm_exports.def`). The 37 TWoW lab exports are a TWoW adapter matter, bumped when TWoW moves to this contract | **closed** |
| 3 | Gate check 2 versus the ServerTrace seam calls in `src/game/Mcm` | Moot: the gate is a pure function over file bytes (no module code, no seam); since API 1.66 the reference core has the ServerTrace seam (E.6); `McmSeams.h` stays empty and `.trace mark` is implemented by `mod-lab` | **closed** |
| 4 | Id base 1000 for commands and conditions: no collision with TWoW custom ids | TWoW's own command ids end at 199 (`SCRIPT_COMMAND_MAX` = 200, `mcm-core-dev`) and its condition ids at 118, so the base holds; ids of another numbering go through the row translators and `McmOverrideScriptCommand`. One collision found: `SCRIPT_COMMAND_DISABLED = 9999` in both cores | **closed**, with D4 |
| 5 | Static-mode boot and Linux build not proven | Unchanged: the lab is Windows-only; the ELF reader is untested | **for the manager** (D2) |
| 6 | Publication: nothing shown before the director says send | Unchanged; this repository is on our GitLab only | **for the manager** (D3) |

## G.4 Decisions for the manager (each with a recommended default)

| id | decision | recommended default |
|---|---|---|
| D1 | Load line form | Keep the reference lines of A.6 as normative; the TWoW adapter adopts them when it moves to 1.62 (the acceptance checks already read them) |
| D2 | Platforms of 1.0 | Declare 1.0 for Windows / MSVC x64 / dynamic CRT only; Linux and static mode marked "unverified" until a run exists |
| D3 | Publication | GitLab only, nothing public, until the director says send |
| D4 | Freeze point | Declare 1.0 = this contract at 1.62 after M4 is fixed; tag `mcm-api-1.0` on the core at that commit (it becomes `abi_diff.py`'s default baseline); majors stay 1, minors continue |
| M2 | Appended virtuals of 59/60 | Accept as a recorded exception (all modules are built in-tree with the core); from now on a new callback is an `OnMcmHook` id, never a virtual |
| M3 | `const` args with out fields | Keep the signature (changing it is major); make the `const_cast` normative in D.2 |
| M4 | Offline gate | Point `abi_diff.py` / `api_check_nm.py` at `src/mangosd/mcm_exports.def`, re-dump `abi/`, add `McmHookId` to the dumped enums; one core change before the freeze |
| M5 | Game-specific names in the core surface | Keep (renaming is major); id 14 and `hardcore_status` stay reserved, documented as such |
| M6 | Command id 9999 | `McmRegisterScriptCommand` refuses 9999 (a minor change); document it as reserved |
| M7 | `mod-lab.Enable` | Make the module read it (0 = register nothing), as its conf text says |
