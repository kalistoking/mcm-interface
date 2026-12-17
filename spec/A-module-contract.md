# A. Module contract and lifecycle

## A.1 What a module is
A module is a folder `modules/<name>/` of the core's source tree with a `src/` directory (that is what makes CMake discover it). It is built with the same compiler, flags and headers as the core, in one of three linkages chosen at configure time: `MODULES=disabled` (default), `static` (linked into the executable) or `dynamic` (one shared library, `<name>.dll` on Windows, `lib<name>.so` elsewhere); a per-module cache variable overrides the default. Optional files in the folder: `conf/<name>.conf.dist` (copied to the module config directory), `data/sql/{auth,character,world}/` (migrations), `<name>.cmake` (CMake hooks, included in the phases `DISCOVERY` and `POST_TARGETS`), `VERSION` (first line = `module_version`), `mcm_caps.txt` (one required capability per line, `#` comments).

A module owns no thread. It registers script objects with the core's registries and, optionally, extensions (D.6). Modules are never unloaded while the core runs.

## A.2 Entry points
The build generates every entry point; the author writes only the registration function.

| symbol | kind | required | purpose |
|---|---|---|---|
| `mcm_module_info_blob` (`MCM_INFO_SYMBOL`) | `McmModuleInfo const`, C linkage, placed in section `.mcminfo` (PE) / `mcminfo` (ELF) | yes (dynamic) | the identity the gate reads from the file (chapter B). Data, not code |
| `AddModulesScripts` | `extern "C" void ()`, exported | yes (dynamic) | calls the module's registration function(s); called once, after the gate passed |
| `McmRegisterExtensions` | `extern "C" void ()`, exported | no | early registration of extensions (script commands, conditions, row translators, target types, flags, loaders) before the world tables those extensions translate are read |
| `Add<id>Scripts` | `void ()`, written by the author | yes | creates the module's script objects. `<id>` is the module name with every character outside `[A-Za-z0-9_]` replaced by `_`: `mod-lab` gives `Addmod_labScripts` |

A static module has no identity blob (it is part of the core's own build) and is called from the core's generated static loader.

## A.3 Which modules are loaded, and from where
The list of dynamic modules is fixed at build time (`MCM_DYNAMIC_MODULES`, a comma-separated compile definition of the host built from the modules configured as `dynamic`). There is no run-time directory scan in the reference implementation.

For a module name `N` the core tries, in order: `MCM_DYNAMIC_MODULES_INSTALL_DIR` (when set at build time), `modules/`, `lib/modules/`, `../lib/modules/`, then the bare library name (system search path).
- A candidate that does not exist is skipped.
- The first existing candidate is checked before loading (A.5). A refusal there ends the attempt for `N`: later candidates are not tried.
- If the system loader then fails to open that candidate, the next candidate is tried.
- No candidate opened: `Could not load dynamic module N from configured module directories.`

## A.4 Order of events (normative)
1. Early phase, called by the world before the condition and script tables are read (`McmRunEarlyModuleLoader`): for each dynamic module in list order, pre-load check (A.5), open the library, resolve `AddModulesScripts` (missing = refused), run `McmRegisterExtensions` if exported. Script objects are not created yet.
2. The core loads its world data and its own script tables; the module script loaders registered in step 1 run after them (`McmRunScriptLoaders`).
3. Script phase (`AddConfiguredModulesScripts`, from the script manager's initialisation): the ABI line is logged once (B.6), static modules register, then for each dynamic module `AddModulesScripts` runs and the load line is logged.
4. `OnStartup` of every world script, then `MCM_HOOK_WORLD_STARTED` (D, id 1) to every world script, then the registries are sealed (D.6). From here on no registration, no `McmWantHook`, no alias is accepted.
5. A refused module is skipped. **The world MUST still start.** A refusal is never fatal and no switch turns a refusal into a warning.
6. No module code may run before the gate has passed. The gate reads the identity from the file (B), so static initialisers and `DllMain` of a refused library never run. A module MUST NOT touch core state from static initialisation anyway: the initialisers of an accepted module run when it is opened, before step 3.
7. A core built with the static CRT (`-mt` in the toolchain tag) loads no dynamic module at all and logs why.

## A.5 Pre-load check
Before the system loader sees the file, the core reads it as an image and refuses without running any module code when:
- Windows: the file is not a 64-bit PE image; the gate (B.6) refuses the identity section; the module imports from the host executable a symbol the host does not export (the count and the first 8 names are logged).
- ELF: the file is not a 64-bit little-endian ELF image; the gate refuses the identity section. The import comparison is Windows-only (on ELF the host links with `-rdynamic`; see C.5). The ELF reader is written but untested.
A file the core cannot read is left to the system loader. The system loader stays the final judge.

## A.6 Log lines (what acceptance checks read)

| when | level | line |
|---|---|---|
| once, script phase | MINIMAL | `MCM ABI ScriptInfo=<n> Map=<n> ScriptMgr=<n> InstanceData=<n> Spell=<n> Aura=<n> SpellAuraHolder=<n> api=<maj>.<min> family=<f> strict=<hex16> tool=<tag>` |
| static CRT core with dynamic modules listed | ERROR | `MCM: this core is built with the static CRT (<tag>): dynamic modules are not loaded.` |
| gate passed, module has a version text | MINIMAL | `MCM module <name>: version <v>, API <maj>.<min-built>.` (logged in the early phase) |
| refused before loading | ERROR | `MCM module <name>: refused before loading (nothing of it ran): <code>: <text>` (gate codes and texts: B.6) or `... : not a PE image`, `not a 64-bit PE image`, `<n> import(s) from <host> it does not export, e.g.` + up to 8 names |
| no `AddModulesScripts` | ERROR | `Dynamic module <path> is missing required symbol AddModulesScripts.` |
| loaded | MINIMAL | `Loaded dynamic module <name> from <path>.` |
| not found | ERROR | `Could not load dynamic module <name> from configured module directories.` |
| world started | MINIMAL | `MCM hook 1: <n> world scripts, <m> handled it` |
| registration after the seal | ERROR | `MCM: <what> registered after start-up refused: the registries are sealed once the world has started.` |

## A.7 Unload
Modules are never unloaded while the core runs. Per-object module data is released by the core when the object is destroyed (D.7); the libraries stay mapped until the process exits.
