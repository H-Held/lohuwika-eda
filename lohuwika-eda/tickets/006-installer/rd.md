# 006 - Installer for the optional KiCad fork

- Status: blocked
- Difficulty: hard (Windows installer of a large C++ program, version check against separately installed parts, clean uninstall)
- Task: none
- Requested by: Henry
- Locked by: none
- Base: mspice-eda/10.0-dev
- Branch: ticket/006-installer
- Merge into: mspice-eda/10.0-dev
- Needs: eda#001: fork builds with MSVC and its tests pass; eda#005: version info and compat.json
- Related: LoHuWiKa#020 (`lohuwika --version --json`), LoHuWiKa#021 (lohuwika-eda), studio#007, emu#003
- Decision: Henry, 2026-12-03 (scope: fork installer only)
- Version impact: Y

## Goal

Installer for lohuwika-eda only. The main installer for LoHuWiKa and Studio (with
optional parts by checkbox) is **not** in this repository and not part of this
ticket (Henry, 2026-12-03). This installer contains no LoHuWiKa, Studio, emu or
lohuwika-eda code or binaries, so the GPLv3 tree stays free of LoHuWiKa code
(Apache-2.0 with Commons Clause). It only finds separately installed parts and
checks their versions.

## Requirements

- R1: Installer for Windows x64 built by a script in `lohuwika-eda/installer/`.
  Installs the fork only. Which technology (NSIS, WiX or other): verify what the
  KiCad packaging uses, record the choice in `PROGRESS.md`.
- R2: The installer and `lohuwika-eda/installer/` contain no binary or source of
  LoHuWiKa, Studio, emu or lohuwika-eda, and no download of them. A check script
  `installer/check_no_lohuwika.ps1` proves this.
- R3: After install, the installer looks for separately installed parts:
  `lohuwika` and `lohuwika-eda` in `PATH` (and the location the main installer
  records, once it exists). For each found part it runs the version command
  (`lohuwika --version --json`, LoHuWiKa#020; lohuwika-eda per LoHuWiKa#021) and
  compares with `compat.json` (eda#005). Mismatch: shows the text of eda#005
  `check_peer`, install still succeeds. Part not found: no check, no error, one
  log line `not installed: <part>`.
- R4: Silent mode: `installer.exe /S`. Exit code 0 on success, also with a
  version mismatch (written to the log); 1 on any install error.
- R5: Uninstall removes only what the installer put there. User projects,
  settings and separately installed parts stay.
- R6: Licence page shows the fork licence text (GPLv3), same bytes as
  `LICENSE.GPLv3` of the build.

## Edge cases and errors

- Version command of a found part hangs: timeout 10 s, log line
  `version check timed out: <part>`, install still succeeds.
- Disk full: stop, remove partial files, report free and needed space.
- Release rights: open legal question (LoHuWiKa `docs/OPEN_QUESTIONS.md`). This
  ticket builds the installer. It does **not** publish it.

## Affected areas

- `lohuwika-eda/installer/` (new): scripts, licence page, `check_no_lohuwika.ps1`.
- `lohuwika-eda/docs/TESTING.md`, `lohuwika-eda/CHANGELOG.md`.
- No KiCad source file.

## Out of scope

- Main installer for LoHuWiKa and Studio (outside lohuwika-eda; no ticket yet).
- Installing or downloading any other part.
- Publishing a release, tags, signing certificates (needs Henry).
- Linux and macOS installers.

## Decisions and assumptions

- 2026-12-03: Henry: `lohuwika-eda/installer/` is only the installer of the
  optional KiCad fork. The main installer for LoHuWiKa and Studio stays outside
  lohuwika-eda.
- 2026-12-03: version mismatch is a warning, not an install failure, because
  the parts are installed and updated separately (assumed).
