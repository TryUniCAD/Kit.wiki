<!--
SPDX-License-Identifier: MIT
SPDX-FileCopyrightText: Copyright (c) 2026 Parashell, Odin Glynn-Martin, Stephen Harcourt
-->

# Policy and governance

The authoritative workflow is [standard-pr-practice](https://github.com/TryUniCAD/Kit/blob/1149072d8301f922c105d97faf04dc9873558aa0/.agents/skills/standard-pr-practice/SKILL.md), reached through [AGENTS.md](https://github.com/TryUniCAD/Kit/blob/1149072d8301f922c105d97faf04dc9873558aa0/AGENTS.md) and [CLAUDE.md](https://github.com/TryUniCAD/Kit/blob/1149072d8301f922c105d97faf04dc9873558aa0/CLAUDE.md). Its [complete standards index](https://github.com/TryUniCAD/Kit/blob/1149072d8301f922c105d97faf04dc9873558aa0/.agents/skills/standard-pr-practice/references/Standards/Index.md) contains the preserved rules and conflict precedence. The removed Kiro generator is not part of the current workflow.

## Repository gates

- Path policy checks PascalCase file stems, ASCII spelling, and directory density.
- Python checks cover formatting, lint, typing, explicit imports, and steering.
- SPDX, workflow pinning, workflow security, and preserved-standards checks protect repository metadata.
- `CI Agg` inventories applicable CI; reviewer status is separate.
- `Merge queue acceptance` defers heavy work on PRs and runs acceptance and heavy security analysis on merge-group candidates.

The checked-in [queue guide](https://github.com/TryUniCAD/Kit/blob/1149072d8301f922c105d97faf04dc9873558aa0/MergeQueue.md) describes intended operation. Live GitHub rulesets must be inspected before enrollment; this documentation does not prove that those settings are active or that every required gate is enforced. Never infer queue acceptance from green PR checks or alter protections to obtain a merge.

## Documentation and gotchas

Every repository addition requires a new [change entry](https://github.com/TryUniCAD/Kit/wiki/Changes-Index), relevant guide updates, and links in the PR. Discoveries must be recorded in [Gotchas](https://github.com/TryUniCAD/Kit/wiki/Gotchas-README) before finishing. Generated documentation receives the same review, source verification, naming, and licensing checks as manually authored content.

## Security and acceptance

Follow [SECURITY.md](https://github.com/TryUniCAD/Kit/blob/1149072d8301f922c105d97faf04dc9873558aa0/SECURITY.md) for reporting and [archive validation](https://github.com/TryUniCAD/Kit/blob/1149072d8301f922c105d97faf04dc9873558aa0/src/convert/adapters/freecad/Archive.py) for concrete input limits. Security scanners and structural policy checks establish different facts; neither proves that a target CAD application can load, edit, and rebuild a converted model.

Research exemptions are scoped to `re/`. Production output still requires [no CAD runtime](https://github.com/TryUniCAD/Kit/blob/1149072d8301f922c105d97faf04dc9873558aa0/.agents/skills/standard-pr-practice/references/Standards/Portable/NoCadRuntime.md), [no donor blocks](https://github.com/TryUniCAD/Kit/blob/1149072d8301f922c105d97faf04dc9873558aa0/.agents/skills/standard-pr-practice/references/Standards/Portable/NoDonorBlocks.md), and [lossless parametric acceptance](https://github.com/TryUniCAD/Kit/blob/1149072d8301f922c105d97faf04dc9873558aa0/.agents/skills/standard-pr-practice/references/Standards/Portable/LosslessTranslation.md).
