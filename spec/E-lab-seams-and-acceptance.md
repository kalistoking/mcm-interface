# E. Lab seams and acceptance

## E.1 Lab seams are optional
A release world loads no lab module and behaves as it always did. The core carries only seams with release defaults; the commands live in a lab module (`mod-lab` in the reference core).

**`src/game/Mcm/McmLab.h`** (exported, `McmLab*` in the export list):

| seam | functions | default | consumed by the core at |
|---|---|---|---|
| timer scale | `McmLabScale()`, `McmLabSetScale(f)` (0.01..1000, else false), inline `McmLabScaled(ms)` | 1.0 (input returned unchanged) | event AI timers (`CreatureEventAI`), script step delays and the script schedule (`Map`) |
| decision clock | `McmLabClockOffset()`, `McmLabSetClockOffset(s)` (whole minutes, abs <= 400 days), `McmLabLocalTime(now)` | offset 0 | `CONDITION_LOCAL_TIME` (`Conditions.cpp`) |
| forced draws | `McmLabRollScope(entry)` (RAII: the creature entry whose AI update or script run is on this thread), `McmLabRollEntry()`, `McmLabSetRangeHook(fn)` (urand/irand), `McmLabSetPickHook(fn)`, `McmLabTryForcePick(suitable)` | null hooks force nothing | scope: creature AI update (`Creature.cpp`) and a creature-sourced script command (`Map.cpp`); range hook: `urand`/`irand` (`Random.cpp`); pick hook: `Creature::SelectAttackingTarget` |

**`src/game/Mcm/McmSeams.h`**: `MCM_SEAM_STEP_FAILED()` and `MCM_SEAM_EVADE(unit, what)`, observer calls in script code. Empty in a core without an observer; `Mcm/` code names only these macros.

A core without a lab module MUST behave identically with the seams at their defaults. A lab module MUST install its hooks only from its own start-up (`mod-lab` does it in `OnStartup`).

## E.2 Acceptance checks
Offline (run in the change that needs them):

| check | command | passes when |
|---|---|---|
| gate table | `cl /nologo /EHsc /std:c++14 /I src/game/Mcm tools/mcm/gate_test.cpp && gate_test.exe` | exit 0, every row |
| layout baseline current | `python tools/mcm/abi_dump.py <core> --check` | exit 0 (headers and `abi/` agree) |
| version raised enough | `python tools/mcm/abi_diff.py <core> [<old-ref>]` | exit 0; prints `none`, `minor (...)` or `MAJOR (...)` |
| export list covers the modules | `python tools/mcm/gen_exports.py ... --build-dir <build> --check` | exit 0 after building the modules |
| export list regenerated | `python tools/mcm/gen_exports.py ... --out src/mangosd/mcm_exports.def --build-dir <build>` | writes nothing new, or the new entries are reviewed and the minor is bumped |
| Map member hook | `python tools/mcm/map_hook_layout_check.py <base> <core> <rsp>` | exit 0 (identical layout in three configurations) |
| ELF imports (Linux only) | `python tools/mcm/api_check_nm.py <def> <mangosd> <module.so>...` | exit 0 |

Boot (Windows lab; card names a-d of the 2026-12-15 spec kept):

| card | what | passes when (log) |
|---|---|---|
| a | wrong-ABI module refused, no code run | `MCM module <name>: refused before loading (nothing of it ran): <code>: ...`; no line of the module itself |
| b | ABI line and one load line per module | `MCM ABI ... api=1.62 family=vmangos-1.12 strict=<hex> tool=<tag>`; `Loaded dynamic module <name> from <path>.` per accepted module |
| c | module's own line | the line the module logs from its `OnStartup` |
| d | world starts and accepts a login | `MCM hook 1: <n> world scripts, <m> handled it`, then a login |
| e | guarded hook reaches a module | the module's own line from inside `OnMcmHook` for an id it asked for with `McmWantHook` |

Per minor bump the change MUST carry: the new id / export / capability, the paragraph in the core's adapter text, `abi_dump --check` clean, and `gen_exports --check` clean on the module build.
