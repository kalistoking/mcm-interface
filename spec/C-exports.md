# C. Exports (what a module may bind to)

## C.1 The rule
Every core symbol a module imports MUST be exported by the host executable. A module that imports a symbol the host does not export is refused before any of its code runs (A.5). The interface does not name the symbols: each core derives its list from reviewed inputs and checks it against the modules it builds.

## C.2 The export list (Windows, reference implementation)
`src/mangosd/mcm_exports.def` is linked into `mangosd.exe`; `WINDOWS_EXPORT_ALL_SYMBOLS` is not used. 7701 entries at 1.79 (131 of them `DATA`; 7700 at 1.77, 7148 lines at 1.62) (Windows limit 65,535). It is generated, never edited by hand, from two reviewed files:

| file | a line means |
|---|---|
| `modules/mcm_export_classes.txt` | a class: every member a core library defines is exported, plus its vtable and its `Singleton<T>` statics. Members whose parameters are templates (`std::map`, `std::vector`) are included |
| `modules/mcm_export_symbols.txt` | `name` / `Ns::name`: a free function (every overload) or a namespace-level variable; `=<mangled> [DATA]`: one exact symbol (a single member, a single overload, or a symbol `mangosd` itself defines) |

Free functions named `Mcm*` are selected by their prefix, except a helper that is `inline` in a `src/game/Mcm/*.h` header (a module compiles its own copy; the library carries an out-of-line copy only when the optimiser chose so, and selecting it would make the list depend on inlining).

## C.3 Append-only
The generator keeps every entry already in the committed `.def` ("pinned") as long as the core still defines the symbol, even when neither list selects it any more. A committed entry the libraries no longer define ("gone": renamed or removed) makes the run refuse to write and list it; it is dropped only with `--drop-gone` after review, and dropping one is a major change. Lambda instantiations are never selected and drop by themselves. Output is sorted and byte-identical for the same libraries and lists.

To publish a new symbol: add a line to one of the two lists, regenerate, bump `MCM_API_MINOR`.

## C.4 `tools/mcm/gen_exports.py`
Run from a Release build directory; it reads `dumpbin` of every core library (`CORE_LIBS`) and of `mangosd`'s own objects. Always pass the whole build directory: a symbol missing from the given libraries counts as gone.

    python tools/mcm/gen_exports.py --classes modules/mcm_export_classes.txt --symbols modules/mcm_export_symbols.txt \
        --out src/mangosd/mcm_exports.def --build-dir <build> [--config Release] [-v]

`--check` (writes nothing; run after building the modules) reads the undefined externals of every `modules/mod_*.dir/<config>/*.obj` and fails, naming the module, when the core defines one of them and the `.def` lacks it. It works from object files, so it catches the gap even when the module's link already failed, and it lists what a regeneration would add. The full procedure is in the core's `tools/mcm/README.md`.

## C.5 Data symbols, header statics, linking
- **Data**: an exported variable is exported as `DATA` and declared import-qualified in its header for module builds. A plain `extern` against a data export links but reads a copy.
- **One instance of header statics**: singletons, `ScriptRegistry<T>` and similar templates exist once, in the executable; modules see an import declaration. A module that got its own copy would register into a registry nobody reads.
- **No core link into a module**: a dynamic module links the executable's import library only, never the static game/shared/framework libraries (duplicate statics, LNK2005). The module CMake does this for every module.
- **ELF**: the host links with `-rdynamic`, so a module can bind to any core symbol and the loader compares nothing. `tools/mcm/api_check_nm.py` is the offline gate there (module undefined symbols against the export list); it is not part of the Windows procedure.

## C.6 What the list means for the version
Adding entries is a minor change; removing or changing one is a major change. Regenerating the list without adding a list line (minor 62: six symbols the lists already selected appeared) is still a minor bump, because modules built afterwards may import them.
