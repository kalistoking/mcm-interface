# F. Distribution

## F.1 What exists at 1.62
| thing | form | where |
|---|---|---|
| this interface | Markdown, no code | repository `mcm-interface` |
| reference core | a vmangos fork with the MCM layer (`src/game/Mcm/`, `src/mangosd/DynamicModules.cpp`, `mcm_exports.def`, `abi/`, `tools/mcm/`, `modules/` CMake) and remote `upstream` = vmangos/core | repository `mcm-tortoise-vmangos-core`, branch `main` |
| modules | folders `modules/mod-*` of the core repository, built with the core (A.1) | same repository |
| module data | dated SQL in each module's `data/sql/{auth,character,world}/` | same repository; the world database itself in `mcm-tortoise-vmangos-db` |

The 17-patch series and `install.ps1` of the 2026-12-15 distribution draft stopped at about API 1.8; the layer is now carried as commits on the core branch, not as a regenerated patch series (see `DIVERGENCES.md`).

## F.2 Building a module against a core
1. `modules/create_module.sh mod-<name>` (refuses to overwrite) or copy a module folder.
2. Configure the core with `-DMODULES=dynamic` (or a per-module cache variable), build. The generated loader puts the identity blob, `AddModulesScripts` and the call of `Addmod_<name>Scripts` into the library (A.2).
3. Optional `VERSION` and `mcm_caps.txt` in the module folder fill `module_version` and `required_caps`.
4. After the module build: `gen_exports.py --check` (C.4). A missing export is a core change (list line + regeneration + minor bump), never a module workaround.
5. Install the library into one of the search directories (A.3) of a host built with that module in its dynamic list.

## F.3 Binary compatibility promise
Within API major 1, on the same core family and toolchain tag, with an equal strict fingerprint: a module built for minor N runs on every core minor >= its `api_minor_required` (the generated default is N). Anything else is refused at load (B.6). Exceptions are listed in `spec/G-stability.md` ("moving").

## F.4 Not in the distribution
Bots, game-specific content, licence review, a Linux build (the loader paths exist; nothing was built or run on Linux).
