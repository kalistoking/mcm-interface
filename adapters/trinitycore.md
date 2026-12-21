# Adapter: TrinityCore (stub)

Not started. No code exists. When a port begins, this file records, against the chapters of `spec/`:

- the core family string (one per family, e.g. `tc-<version>`) and the client build in the toolchain tag;
- the strict class list where TrinityCore's names differ (B.3), and the script hook families it has instead of `WorldHook` / `PlayerHook` / `UnitHook` / `ServerHook`;
- the reserved block's classes (B.4);
- which hook ids 1..62 it can fire and where (an id it cannot fire is never sent; the number stays reserved);
- its export mechanism (C) and its module discovery (A.3);
- its lab seams (E.1).

The interface keeps one API number line across families: a module states the minor it needs, the gate refuses on family and toolchain.
