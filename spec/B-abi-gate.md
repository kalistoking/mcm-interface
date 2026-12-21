# B. The ABI gate

## B.1 Purpose
A C++ module built against one core build can corrupt a core of another build without any error. The gate turns that into a logged refusal before any module code runs. It checks identity and layout evidence the module carries; it does not prove binary compatibility (B.8).

## B.2 `McmModuleInfo` (`src/game/Mcm/McmModuleInfo.h`)
Plain data, no pointers, fixed size, no game header. The module's generated loader builds one constant of it into a named section; the core reads it from the file.

| field | type | meaning |
|---|---|---|
| `magic` | char[8] | `"MCMINFO"` + NUL (`MCM_INFO_MAGIC`) |
| `format_version` | u16 | `MCM_INFO_FORMAT` = 1. Changing the layout of this struct raises it; a reader that does not know the format stops after the first 12 bytes and refuses |
| `struct_size` | u16 | `sizeof(McmModuleInfo)` of the module's build; MUST equal the core's |
| `api_major` | u16 | `MCM_API_MAJOR` the module was built against |
| `api_minor_built` | u16 | `MCM_API_MINOR` the module was built against |
| `api_minor_required` | u16 | lowest core minor it runs on; MUST be <= `api_minor_built`. The generated default is the built minor |
| `flags` | u16 | low byte informational (ignored when unknown), high byte must-understand (an unknown bit refuses). No bit is defined yet |
| `abi_strict` | u64 | `McmAbiStrict()` as compiled into the module (B.3) |
| `core_family` | char[16] | `MCM_CORE_FAMILY`, e.g. `vmangos-1.12` |
| `toolchain` | char[64] | the toolchain tag (B.5) |
| `name` | char[48] | the library file name without extension |
| `module_version` | char[32] | free text from the module's `VERSION` file, logged only |
| `core_build` | char[48] | the core commit the module was built from (`REVISION_HASH` when `revision.h` exists), "" when unknown. Not read by the gate |
| `required_caps` | char[256] | capability names, each followed by `'\n'`; "" when none. Filled from the module's `mcm_caps.txt` |

Every text field MUST contain its NUL inside the field.

Section names: `.mcminfo` (PE, 8 characters, the longest a PE section name can be), `mcminfo` (ELF). Symbol: `mcm_module_info_blob`. The generated loader asserts at compile time that the fingerprint is a constant.

## B.3 Fingerprints (`src/game/Mcm/abi_layout.h`, constexpr, header-only)
FNV-1a 64, computed by each side from the headers it was compiled with. `McmAbiStrict()` mixes, in this order:
1. `sizeof` of the strict list: `ObjectGuid, Object, WorldObject, Unit, ZoneScript, InstanceData, ScriptedInstance, CreatureAI, ScriptedAI, GameObjectAI, SpellScript, AuraScript, Script, ScriptInfo, ChatHandler, SpellEntry, CreatureInfo`, then `AreaTriggerEntry, MapEntry, FactionEntry, CreatureEventAI, CreatureEventAI_Event, CreatureEventAIHolder, EventMap, WorldPacket, CreatureGroup, HostileReference, MovementInfo, AbilityTimer, ScriptedEvent, PlayerCacheData` (31 classes; the first 17 are the list of 1.62, the other 14 came with the baseline corrections of minors 69-71, see CHANGES.md);
2. the offset of the reserved block in `WorldObject` and in `Unit`;
3. `McmHookEnumHash()`: name and value of every enumerator of the four script hook families (`WorldHook`, `PlayerHook`, `UnitHook`, `ServerHook`, generated from `src/game/Mcm/*Hooks.inc`) and each family's end value;
4. name and `sizeof` of the 43 script families a module derives from (`ScriptObject`, `WorldScript`, `PlayerScript`, ... `TicketScript`; `MCM_SCRIPT_FAMILY_LIST`; earlier versions of this text said 45, the list has 43);
5. `MCM_API_MAJOR`.

A mismatch refuses. The lists and their order are part of the contract.

The loose list (`Map, Creature, Player, GameObject, Spell, Aura, SpellAuraHolder, ScriptMgr`) is in no run-time value: these classes may grow at the tail, their reserved block is the tail. The offline dump (B.7) watches them.

The `McmHookId` numbers of chapter D are not in the fingerprint; they are append-only by rule and review.

## B.4 Reserved block (`src/game/Mcm/McmReserved.h`)
`MCM_RESERVED_BLOCK` (four `u64` words and one pointer `m_mcmExt`, private, friend `McmReservedAccess` only) is the last member of `WorldObject`, `Unit`, `Creature`, `Player`, `GameObject` and `Map`, enforced by `static_assert` in `abi_layout.h`. A module never reads or writes it. The core uses `m_mcmExt` of `WorldObject` and `Map` for the module store (D.7); the other words are spare for later minors, so these classes keep their size and offsets.

## B.5 Toolchain tag
`<compiler><ptr><crt><stl><eluna><client><config>`, computed from compile-time macros:

| part | values |
|---|---|
| compiler | `msvc-v14x`, `clang`, `gcc`, `cc` |
| ptr | `-x64`, `-x86` |
| crt (MSVC) | `-md`, `-mdd` (debug DLL CRT), `-mt` (static CRT); empty elsewhere |
| stl | `-idl<_ITERATOR_DEBUG_LEVEL>` (MSVC), `-cxx11abi<0|1>` (libstdc++), else empty |
| eluna | `-eluna0`, `-eluna1` |
| client | `-cb<SUPPORTED_CLIENT_BUILD>` |
| config | `-rel` (`NDEBUG`), `-dbg` |

Example: `msvc-v14x-x64-md-idl0-eluna0-cb5875-rel`. Any difference refuses. A `-mt` core loads no dynamic module (A.4).

## B.6 The gate: decision table (`McmGateDecide`, `src/game/Mcm/McmGate.h`)
One pure function (no I/O, no logging), run on the bytes of the identity section. First failing row is the verdict:

| # | code | refuses when | log text after `<code>: ` |
|---|---|---|---|
| 1 | `no-info` | no identity section | no MCM identity section: not an MCM module, or built before the gate; rebuild it |
| 2 | `bad-magic` | fewer than 12 bytes or wrong magic | the identity section is not an MCM identity; rebuild the module |
| 3 | `bad-format` | `format_version` != 1 | identity format N, this core reads 1: rebuild the module or update the core |
| 4 | `bad-size` | `struct_size` != core's sizeof, or section shorter | identity section has the wrong size; rebuild the module |
| 5 | `malformed` | a text field without NUL, or `api_minor_required` > `api_minor_built`, or `required_caps` not `'\n'`-terminated | identity is malformed (...); rebuild the module |
| 6 | `name` | `name` != the module name the core asked for | identity names the module X |
| 7 | `family` | `core_family` differs | built for core family X, this core is Y |
| 8 | `toolchain` | tag differs | built with toolchain X, this core is Y |
| 9 | `api-major` | `api_major` differs | built for MCM API N.x, this core is M.m: rebuild the module |
| 10 | `strict` | `abi_strict` differs | layout fingerprint differs although the API major is equal: the core or the module was built from changed headers |
| 11 | `need-newer-core` | `api_minor_required` > core minor | needs MCM API M.r, this core has M.m: update the core |
| 12 | `flags` | a must-understand flag bit the core does not know | has a must-understand flag this core does not know; update the core |
| 13 | `capability` | a name in `required_caps` is not in `McmCapabilities.inc` | needs the capability X, this core does not have it |

`api_minor_built` below the core minor loads (a module built for an older minor runs on a newer core). `tools/mcm/gate_test.cpp` runs the function over every row plus the accept rows (22 cases).

## B.7 Version rule and the offline gate
- **Minor** (modules keep running): a new export, a new hook id, a new capability, a new enum value at the end, a member taken from a reserved block or kept in the store, and the one padding exception: a new **named member of a strict class that exactly fills inter-member padding** (same `sizeof`, every existing member keeps its offset, name and alignment, no virtual changes). Such a member is advisory only: a module built against the older header leaves that padding as garbage, so the core MUST read it only where a wrong value changes nothing but diagnostics (for example the server trace's `ScriptInfo::trace_table` / `trace_step`), MUST zero-initialise it in every object it builds or copies, and MUST NOT let its value change behaviour or crash. `abi_diff.py` classifies exactly this case as minor (`tools/mcm/abi_diff_test.py`); any other new member of a strict class stays major.
- **Major** (every module is rebuilt): a new, removed or reordered virtual in a reachable class; a member added to or resized in a strict class outside its reserved block; a changed signature; a renumbered enum; a compiler, STL or CRT change.
- Offline: `tools/mcm/abi_dump.py` (compiler class-layout report of `tools/mcm/abi_probe.cpp` into `abi/layout-vmangos-1.12-msvc.txt`, module-visible enums into `abi/enums.txt`; `--check` = exit 1 when stale) and `tools/mcm/abi_diff.py <core-root> [<old-ref>]` (prints `none | minor | MAJOR`, exit 1 when the version was not raised enough). A core MUST regenerate and diff the baseline in every change that touches a reachable class. The run-time gate is the safety net, not the check.

## B.8 What the gate does not do
- It does not see a virtual added to a class whose `sizeof` is unchanged (only the offline dump does).
- It compares sizes and two offsets, not member offsets.
- `core_build` is carried but not enforced (no exact-build mode).
- Capabilities are matched as strings; a capability's behaviour is versioned only by the API minor.
- Same toolchain only: a module from another compiler is refused, never adapted.
- The ELF reader is untested; there is no ELF import comparison.
