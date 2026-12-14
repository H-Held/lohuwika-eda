# 005 - Version info and compatibility check of the fork

- Status: blocked
- Difficulty: medium (small patch in `kicad-cli version` and IPC common handler, new data file, clear error texts)
- Task: none
- Requested by: Henry
- Locked by: none
- Base: mspice-eda/10.0-dev
- Branch: ticket/005-version-info
- Merge into: mspice-eda/10.0-dev
- Needs: eda#001: fork builds with MSVC and its tests pass
- Related: LoHuWiKa#020, LoHuWiKa#021, eda#004, eda#006, studio#007, emu#003
- Decision: none
- Version impact: Y

## Goal

Every component can ask the fork for its version and the versions it works
with. A wrong combination gives an understandable error, not a crash. The fork
never contains or calls LoHuWiKa code (licence boundary GPLv3 against Apache-2.0
with Commons Clause). It only reports numbers and compares numbers.

## Requirements

- R1: `kicad-cli version --format json` prints one JSON object: `name`
  (`lohuwika-eda`), `version` (SemVer of the fork, for example `0.1.0`),
  `kicad_version` (`10.0.8`), `event_protocol` (integer, `0` while eda#004 is
  not merged), `ipc_extensions` (list of strings).
- R2: IPC request `GetLoHuWiKaEdaInfo` returns the same data. On unmodified KiCad
  this request gives `AS_UNHANDLED`.
- R3: File `lohuwika-eda/compat.json` in the install folder. It lists, per peer
  (`lohuwika-eda`, `LoHuWiKa`, `lohuwika-studio`, `lohuwika-emu`), the version range
  and API or protocol range this fork build works with.
- R4: Function `check_peer(name, version, api)` compares with `compat.json`. It
  returns ok, or an error with the exact text: `incompatible versions:
  <peer> <version> (api <api>) does not work with lohuwika-eda <version>;
  supported: <peer> <range>. Update <peer> or lohuwika-eda.` The text names
  both versions and tells what to do.
- R5: The version of the fork comes from one place only (a file
  `lohuwika-eda/VERSION`), used by R1, R2 and the installer.
- R6: `compat.json` has entries for studio and emu with the placeholders
  `studio#007` and `emu#003` replaced only when those tickets exist.
  Until then these peers are `"unknown"` and `check_peer` returns ok with the
  warning `no compatibility data for <peer>`.

## Edge cases and errors

- Missing or damaged `compat.json`: error `cannot read compat.json: <reason>`,
  exit code not 0 for the CLI, never a crash.
- Peer version not SemVer: error `invalid version '<text>'`.
- `--format` value unknown: existing KiCad text `Invalid format`, exit code
  `ERR_ARGS`.

## Affected areas

- `kicad/cli/command_version.cpp` (existing KiCad file: row in `PATCHES.md`),
  `common/api/api_handler_common.cpp` and a new proto file for R2.
- `lohuwika-eda/VERSION`, `lohuwika-eda/compat.json` (new files), `lohuwika-eda/docs/TESTING.md`,
  `lohuwika-eda/PATCHES.md`.

## Out of scope

- Version check of LoHuWiKa itself (LoHuWiKa#020, LoHuWiKa#021). Event protocol
  (eda#004). Installer (eda#006).

## Decisions and assumptions

- 2026-12-03: JSON from `kicad-cli`, because `kicad-cli version --format` has
  only `plain`, `commit`, `about` today (checked in
  `kicad/cli/command_version.cpp`).
- 2026-12-03: `check_peer` lives in the fork as plain C++. No LoHuWiKa crate is
  linked. (assumed)
