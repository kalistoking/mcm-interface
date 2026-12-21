# G. Stability

State at API 1.79 (reference core `mcm-tortoise-vmangos-core`, `main` at `9c40aa944`, 2026-12-21; each statement below was checked against that code). "Frozen" = changing it is a major change (every module rebuilt) or breaks the acceptance checks; "moving" = expected to change within major 1, or not yet settled.

## G.0 Freeze state
- The tag `mcm-api-1.0` exists on the core (annotated, 2026-12-19, commit `ac3682aa7`, API **1.73**; message: installer proof, 150/150 modules, gates green). It is an ancestor of `main`; 87 first-parent commits lie between the tag and `9c40aa944` (`git rev-list --first-parent --count ac3682aa7..9c40aa944`). It is the default baseline of `tools/mcm/abi_diff.py`; with the tag present `abi/pre-freeze-corrections.txt` is refused (and the file was removed, `54ff68e5b`).
- The frozen contract is the contract at 1.73. Minors 74-79 came after the tag and are additive (CHANGES.md): the runtime module swap (74, 75), the instance-scoped lab knobs (76), the character-creation and event exports (77), hook id 62 for a module-managed bot's release in a dungeon (78), the LFG role check calling two existing `PlayerScript` virtuals plus one export line (79). Minors 78 and 79 fit the rules of G.2 item 1 and need no exception: 78 is one new `OnMcmHook` id (an append to the id range; `MCM_HOOK_COUNT` 62 -> 63, only `abi/enums.txt` changes) and 79 appends no virtual at all (`IsManagedBot` and `GetBotRoles` were added at 1.67, before the tag; the core merely calls them), so the recorded exception M2 for appended script virtuals does not apply to either. The export list grew by one entry (7700 -> 7701), append-only as C.3 requires.
- The planned freeze record ("freeze MCM API 1.0 once the first version of the repositories and the database is done") is still open at 2026-12-21. The tag was cut ahead of it; what remains is the record in the repository and its follow-ups (the spec chapters in this repository, the distribution chapter, the post-1.0 checks). Whether the tag already counts as "the freeze" is a maintainer decision (D4 below).
- `abi/` was regenerated at 1.73 (`827156d3a`: layout dump and enums); the layout dump (`abi/` layout file) did not change at 1.74-1.79 (no layout change since the tag; the check is `abi_diff.py` against the tag). The only change in `abi/` after 1.73 is `abi/enums.txt` at 1.78 (`MCM_HOOK_BOT_REPOP_ENTRANCE = 62`, `MCM_HOOK_COUNT` 62 -> 63; `git diff 14de21df7..9c40aa944 --stat -- abi/` shows that file only). This text did not run `abi_diff.py`; the statement follows the diff of the files.

## G.1 Frozen as 1.0
1. `McmModuleInfo` format 1: field order and sizes (B.2), magic `MCMINFO`, section names `.mcminfo` / `mcminfo`, symbol `mcm_module_info_blob`, `'\n'`-separated `required_caps`, flag byte split (low informational, high must-understand).
2. The gate: `McmGateDecide` rows 1-13 in this order (the enum `McmGateCode` has 13 refusal codes), their codes and meanings (B.6); a refusal is never a warning; no module code before the verdict; `api_minor_built` below the core minor loads.
3. The strict fingerprint recipe: the **31** strict classes in order (B.3), the two reserved-block offsets, the hook-family enum hash, the **43** script families in order, `MCM_API_MAJOR`. The loose list (8 classes) as the offline-only list.
4. `MCM_RESERVED_BLOCK` (4 x u64 + 1 pointer, last member) in `WorldObject`, `Unit`, `Creature`, `Player`, `GameObject`, `Map`.
5. The toolchain tag composition (B.5).
6. The four script hook families as generated from `WorldHooks.inc` (13), `PlayerHooks.inc` (**41**), `UnitHooks.inc` (12), `ServerHooks.inc` (6), and the 43 script family classes' virtuals as they are at 1.73 (including the six virtuals appended at 59, 60, 72 and 73, D.4).
7. `ScriptObject::OnMcmHook(uint32, McmHookArgs const*)`, `McmHookArgs {size, id}`, `McmWantHook`, `MCM_HOOK_WANT_LIMIT` 256, the guard rule (id >= 16), "0 / unchanged = core default".
8. Hook ids 1..**61** (61 was added at 1.68, before the tag; id 62 was added at 1.78 and is additive, see G.2 item 1): number, name, struct, and every existing field's offset and meaning (D.3). Id 14 stays reserved (`MCM_HOOK_PLAYER_HARDCORE_STATUS`, no longer fired).
9. Entry points `AddModulesScripts`, `McmRegisterExtensions`, the `Add<id>Scripts` naming (A.2), the two-phase load order and the seal after hook 1 (A.4).
10. Registry rules: command and condition base 1000, target type base 128, override below 1000, first registration wins, sealed after start; command id 9999 refused; the signatures in `McmExtensions.h` (D.6).
11. The module store API and its ownership rule (D.7).
12. The export list as a set: every entry present at the tag (append-only, C.3), the two-list generation and `--check`; 7701 entries at 1.79 (7700 at 1.77; the set at the tag is a subset of both).
13. The **16** capability names (D.5).
14. The lab seam functions of `McmLab.h` and the two macros of `McmSeams.h`, with their release defaults (E.1).
15. The log lines of A.6 (acceptance checks read them).

## G.2 Still moving
1. **New minors**: hook ids 63+ (62 exists since 1.78), export entries, capabilities, registries. Additive by rule (the rule since the tag: a new callback is an `OnMcmHook` id or a new interface, never an appended virtual).
2. **Appended script virtuals** (D.4: 59, 60 as minors; 72, 73 as pre-freeze corrections): recorded exception M2; the gate does not see it for classes whose size did not change.
3. **Const args, written out fields**: `OnMcmHook` takes `McmHookArgs const*`, modules write out fields through `const_cast`. Decision M3 (unchanged).
4. **Hook ids outside the fingerprint**: `McmHookId` is in the dump `abi/enums.txt` (so `abi_diff.py` sees a changed or removed id value) but not in the run-time strict hash; append-only by gate-of-the-dump plus review.
5. **Must-understand flags**: none defined.
6. **Exact-build mode**: `core_build` is filled and read by nothing (the header now says so; the `Mcm.Module.ExactBuild` text is gone from the code).
7. **Linux/ELF**: reader written, untested; no ELF import comparison; static-mode (`MODULES=static`) boot not proven by these documents. Runtime `module load` is refused on a static-CRT core.
8. **Thread rule** (store access on the owning map's thread; no mutable global state assumed single-threaded): documented, not enforced. Instance maps update on their own threads (the lab knob tables of 1.76 take a mutex).
9. **Game-specific names in the core surface**: hook 14 (`PLAYER_HARDCORE_STATUS`, reserved), `McmHookCharDelete::hardcore_status` (always 0), `CF_IGNORE_HARDCORE_TARGETS` in hook 24 stage 4. Renaming is major. Decision M5.
10. **Enum end markers**: `abi_diff.py` now treats an end marker that is still last and only grew because values were appended before it as minor (`TOTAL_AURAS` is 227 at 1.77; not re-counted at 1.79, no aura enum changed in the 1.78/1.79 diff).
11. **Runtime swap limits** (API 1.74/1.75, core `MCM-ADAPTER.md` "Swapping a module while the server runs"): a module with startup-only extensions (`McmRegisterExtensions`, `McmOverrideScriptCommand`, `McmRegisterCondition`, row translators, target types, script loaders, world hooks, ...) is refused for unload; a module built before 1.74 cannot be unloaded; the library stays loaded until the server stops; instances made before a swap keep the old instance script until reset.
12. **TWoW adapter** is not at the contract (adapters/twow.md); its branch heads were not re-read for this text.

## G.3 The six open decisions of the 2026-12-15 spec

| # | question (2026-12-15) | answer at 1.79 | status |
|---|---|---|---|
| 1 | Unify the vmangos load line with the TWoW form | The reference core prints `Loaded dynamic module <name> from <path>.` and, since the gate reads the file, an extra `MCM module <name>: version <v>, API <maj>.<min>.`; refusals carry the gate code. The proposed `Loaded dynamic module <name> (API ...)` form was never built | **for the maintainers** (D1 below) |
| 2 | `MCM_API_MINOR` steps; 37 TWoW lab exports need a bump | Answered by the code: one minor per additive change, 1 to 79 (65 was never a header value on `main`, CHANGES.md); the lab seams of the reference core are exported (`McmLab*`, 12 entries in `mcm_exports.def`). The 37 TWoW lab exports are a TWoW adapter matter, bumped when TWoW moves to this contract | **closed** |
| 3 | Gate check 2 versus the ServerTrace seam calls in `src/game/Mcm` | Moot: the gate is a pure function over file bytes (no module code, no seam); since API 1.66 the reference core has the ServerTrace seam (E.6); `McmSeams.h` stays empty and `.trace mark` is implemented by `mod-lab` | **closed** |
| 4 | Id base 1000 for commands and conditions: no collision with TWoW custom ids | TWoW's own command ids end at 199 (`SCRIPT_COMMAND_MAX` = 200, `mcm-core-dev`) and its condition ids at 118, so the base holds; ids of another numbering go through the row translators and `McmOverrideScriptCommand`. One collision found: `SCRIPT_COMMAND_DISABLED = 9999` in both cores | **closed**, with D4 |
| 5 | Static-mode boot and Linux build not proven | Unchanged: the lab is Windows-only; the ELF reader is untested | **for the maintainers** (D2) |
| 6 | Publication: nothing shown before the maintainers decide | Decided: see D3 | **for the maintainers** (D3) |

## G.4 Decisions for the maintainers (each with a recommended default)

| id | decision | recommended default |
|---|---|---|
| D1 | Load line form | Keep the reference lines of A.6 as normative; the TWoW adapter adopts them when it moves to the contract (the acceptance checks already read them) |
| D2 | Platforms of 1.0 | Declare 1.0 for Windows / MSVC x64 / dynamic CRT only; Linux and static mode marked "unverified" until a run exists |
| D3 | Publication | The repository is published together with the core `mcm-tortoise-vmangos-core` and the database `mcm-tortoise-vmangos-db` |
| D4 | Freeze point | **Done in part**: the tag `mcm-api-1.0` was cut on the core at API 1.73 (2026-12-19), not at 1.62 as proposed; `abi_diff.py` uses it as baseline. Open: whether this counts as the freeze record (the record is still open) |
| M2 | Appended virtuals of 59/60 | Accept as a recorded exception (all modules are built in-tree with the core); from now on a new callback is an `OnMcmHook` id, never a virtual |
| M3 | `const` args with out fields | Keep the signature (changing it is major); make the `const_cast` normative in D.2 |
| M4 | Offline gate | **Done**: `abi_diff.py` / `api_check_nm.py` read `src/mangosd/mcm_exports.def`; `abi/` re-dumped at 1.73 with `McmHookId` in `abi/enums.txt`; the tag exists |
| M5 | Game-specific names in the core surface | Keep (renaming is major); id 14 and `hardcore_status` stay reserved, documented as such |
| M6 | Command id 9999 | **Done** (`00ce8af46`, 2026-12-17): `McmRegisterScriptCommand` refuses 9999 with a log line; reserved |
| M7 | `mod-lab.Enable` | **Done**: `mod-lab.cpp` reads it (0 = registers nothing; log line `disabled by mod-lab.Enable`) |
