<!-- markdownlint-disable -->

# Hardening Report: cpp-linter--cpp-linter-action/v3.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpp-linter--cpp-linter-action/v3.0.1** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Install cpp-linter' step (action.yml line 368) runs scripts/install.sh or scripts/install.ps1. Both write the CLANG_VERSION env var, which comes from inputs.version, into $GITHUB_OUTPUT as part of the 'cache-key=...' line. install.sh line 63 writes `echo "cache-key=...clang-${clang_version//,/;}"` and line 65 appends it with `} >> "$GITHUB_OUTPUT"`. install.ps1 line 50 builds `$clangVersion = "$env:CLANG_VERSION" -replace ',', ';'` and line 52 writes it with `Out-File -FilePath $env:GITHUB_OUTPUT -Append`. Only commas are replaced. Newline and carriage-return characters are not removed, so a version value containing a newline can add arbitrary key=value entries to the step's outputs (for example 'bin', which a later step executes as CPP_LINTER_BIN). Fix: strip newlines before the write, e.g. `clang_version=$(printf '%s' "${CLANG_VERSION:-}" | tr -d '\n\r')` in bash and `-replace '[\r\n]', ''` in PowerShell.

Locations:

- `scripts/install.sh:65`
- `scripts/install.ps1:52`
- `action.yml:368`

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is interpolated directly in the run: script of the 'Install cpp-linter' step: `run: >- ${{ runner.os == 'Windows' && '& "$env:GITHUB_ACTION_PATH/scripts/install.ps1"' || 'bash "$GITHUB_ACTION_PATH/scripts/install.sh"' }}`. The expression only picks between two constant strings, but the check counts any ${{ }} inside a run: string as a violation.

Locations:

- `action.yml:369`

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is interpolated directly in the run: script of the 'Check out the pull request head for auto-fix' step: `run: >- ${{ runner.os == 'Windows' && '& "$env:GITHUB_ACTION_PATH/scripts/checkout-pr-head.ps1"' || 'bash "$GITHUB_ACTION_PATH/scripts/checkout-pr-head.sh"' }}`. The expression only picks between constant strings, but the check counts any ${{ }} inside a run: string as a violation.

Locations:

- `action.yml:393`

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is interpolated directly in the run: script of the 'Run cpp-linter' step: `run: ${{ runner.os == 'Windows' && '& $env:CPP_LINTER_BIN' || '"$CPP_LINTER_BIN"' }}`. The expression only picks between constant strings, but the check counts any ${{ }} inside a run: string as a violation.

Locations:

- `action.yml:434`

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is interpolated directly in the run: script of the 'Auto-commit clang fixes' step: `run: >- ${{ runner.os == 'Windows' && '& "$env:GITHUB_ACTION_PATH/scripts/auto-fix-commit.ps1"' || 'bash "$GITHUB_ACTION_PATH/scripts/auto-fix-commit.sh"' }}`. The expression only picks between constant strings, but the check counts any ${{ }} inside a run: string as a violation.

Locations:

- `action.yml:474`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection

**Notes:**

github-env-injection: scripts/install.sh now strips \n/\r from CLANG_VERSION (printf | tr -d '\n\r') before writing cache-key to $GITHUB_OUTPUT; scripts/install.ps1 applies -replace '[\r\n]','' before the comma replacement. script-injection: each step whose run: was an expression choosing between bash and pwsh commands (Install cpp-linter, Check out PR head, Run cpp-linter, Auto-commit clang fixes) is split into a non-Windows step (shell: bash) and a Windows step (shell: pwsh), gated by if: runner.os, each with a literal run: command identical to upstream's respective branch. Windows steps use ids install-windows / cpp-linter-windows; consumers (cache restore key, CPP_LINTER_BIN, FIX_PATCH_PATH, step conditions, action outputs) combine both ids with ||. Env blocks of the Run step are duplicated verbatim.

