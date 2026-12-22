# Review guide - MCM module interface

## What this is
The specification of the stable interface between the MCM core and its modules (API 1.79, tag `mcm-api-1.79`): versioning rules, the adapter notes for VMaNGOS, divergences from other servers, and the stability checks.

## Install a clean server
This repository is documentation and specification only; it installs nothing. To install a server use the core repository (`AGENTS.md`, then `REVIEW.md`) together with the database repository.

## What to look at
- `README.md` and `CHANGES.md` - scope and per-minor changes.
- `spec/` - the contract in parts A to G (module contract, ABI gate, exports, hooks, acceptance seams, distribution); `G-stability.md` defines what counts as a breaking change.
- `adapters/vmangos.md` - how the interface maps onto VMaNGOS.
- `DIVERGENCES.md` - deliberate differences.

## Deliberately not included
Module sources (they live in the core repository) and anything internal to our own testing.

## Feedback
Open a GitHub issue: quote the section and say whether it is unclear, wrong or missing.
