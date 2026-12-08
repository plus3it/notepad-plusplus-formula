# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This formula installs and configures Notepad++ on Windows. The `notepad-plusplus` state includes `notepad-plusplus.package` and `notepad-plusplus.config`, and `notepad-plusplus.clean` includes `notepad-plusplus.config.clean` and `notepad-plusplus.package.clean`. On other OS families, both states only print a notification. The package state downloads the installer from `pkg:installer_uri` and runs it silently. The config state sets registry keys (context menu, `notepad.exe` replacement through Image File Execution Options, App Paths), writes `gup.xml` and `config.model.xml` to disable update prompts, and creates `config.xml` in the AppData of each user in `config:npp_admins`. Pillar keys are `pkg:version`, `pkg:installer_uri`, and `config:npp_admins`. When `pkg:version` is empty, `map.jinja` queries the GitHub API for the latest release and sets `pkg:version` and `pkg:installer_uri` from it. CI tests `notepad-plusplus` on `windows-2019`, `windows-2022`, and `windows-2025`.

### Formula-specific files

- `notepad-plusplus/files/npp_install.ps1` and `notepad-plusplus/files/npp_uninstall.ps1`: PowerShell scripts that `package/install.sls` and `package/clean.sls` run with `cmd.script`. `npp_uninstall.ps1` exits 100 when Notepad++ is already absent, and `package/clean.sls` lists 100 in `success_retcodes`.
- `notepad-plusplus/files/gup.xml`: Jinja template for the updater config. It takes `npp_version` from the `context` in `config/file.sls`.
- `notepad-plusplus/_mapdata/`: dumps the `mapdata` values to a file for debugging.

### Deviations from the salt-formula profile

- This is a Windows-only formula. `test.yml` calls only `test-salt-windows.yml`.
- `test.yml` has a `lint_powershell` job. It runs on `windows-latest`, finds every `*.ps1` file in the repository, and runs PSScriptAnalyzer (`Invoke-ScriptAnalyzer -Severity Warning`) on each file. The job fails if any file has a finding.
